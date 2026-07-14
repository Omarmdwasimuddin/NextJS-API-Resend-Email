## NextJS API: Resend Email

#### Visit---> https://resend.com/ ---> login koro ---> click: Create API key ---> copy: API Key---> paste: .env
![](https://imgur.com/7xaM6xi.png)
![](https://imgur.com/2KklBIl.png)

#### Install Package
```bash
npm install resend
```
---

### lib/auth/otp.ts
```bash
import { createHmac, randomInt } from "crypto";
import { env } from "@/lib/validations/env";

const OTP_HMAC_KEY = env.OTP_HMAC_SECRET;
const OTP_LENGTH = 6;
const OTP_EXPIRY_MINUTES = 10;
const OTP_MAX_ATTEMPTS = 5;
const OTP_RESEND_COOLDOWN_SECONDS = 60;

export function generateOtp(): string {
  return randomInt(100000, 1000000).toString();
}

export function hashOtp(otp: string, email: string): string {
  return createHmac("sha256", OTP_HMAC_KEY)
    .update(`${email.toLowerCase()}:${otp}`)
    .digest("hex");
}

export function getOtpExpiry(): Date {
  return new Date(Date.now() + OTP_EXPIRY_MINUTES * 60 * 1000);
}

export { OTP_LENGTH, OTP_EXPIRY_MINUTES, OTP_MAX_ATTEMPTS, OTP_RESEND_COOLDOWN_SECONDS };
```
---

### lib/email/sendEmail.ts
```bash
import { Resend } from "resend";
import { env } from "@/lib/validations/env";
import { log } from "@/lib/logger";

const resend = new Resend(env.RESEND_API_KEY);

export async function sendOtpEmail(to: string, otp: string, name: string) {
  try {
    const { data, error } = await resend.emails.send({
      from: env.EMAIL_FROM,
      to,
      subject: "তোমার Verification Code",
      html: `
        <div style="font-family: sans-serif; max-width: 480px; margin: 0 auto;">
          <h2>Email Verify করো</h2>
          <p>হ্যালো ${name},</p>
          <p>তোমার account verify করার জন্য এই কোডটা ব্যবহার করো:</p>
          <div style="font-size: 32px; font-weight: bold; letter-spacing: 8px; padding: 16px; background: #f4f4f4; text-align: center; border-radius: 8px;">
            ${otp}
          </div>
          <p style="color: #666; font-size: 14px;">এই কোডটা ১০ মিনিটের মধ্যে expire হয়ে যাবে। যদি তুমি এই request না করে থাকো, এই email ignore করো।</p>
        </div>
      `,
    });

    if (error) {
      log.error({ error, to }, "Failed to send OTP email");
      throw new Error("Email send failed");
    }

    return data;
  } catch (error) {
    log.error({ error, to }, "Email service error");
    throw error;
  }
}
```
---

### app/api/auth/signup/route.ts
```bash
import { NextRequest, NextResponse } from "next/server";
import prisma from "@/lib/prisma";
import { log } from "@/lib/logger";
import { handlePrismaError } from "@/lib/errors/handlePrismaError";
import { signupSchema } from "@/lib/validations/user.schema";
import { hashPassword } from "@/lib/auth/password";
import { generateOtp, hashOtp, getOtpExpiry } from "@/lib/auth/otp";
import { sendOtpEmail } from "@/lib/email/sendEmail";

export async function POST(request: NextRequest) {
    const requestId = crypto.randomUUID();
    try {
        log.info(
            { requestId, path: request.nextUrl.pathname, method: request.method },
            "User data received"
        )

        const jsonBody = await request.json();
        const validation = signupSchema.safeParse(jsonBody);

        if (!validation.success) {
            log.warn(
                { requestId, errors: validation.error.flatten().fieldErrors },
                "Invalid User Input"
            )
            return NextResponse.json(
                { status: "fail", requestId, message: "Invalid user input", errors: validation.error.flatten().fieldErrors },
                { status: 400 }
            )
        }

        const { name, email, password } = validation.data;
        const passwordHash = await hashPassword(password);

        const otp = generateOtp();
        const otpHash = hashOtp(otp, email);

        const result = await prisma.$transaction(async (tx) => {
            const user = await tx.user.create({
                data: { name, email, passwordHash, isVerified: false },
                select: { id: true, name: true, email: true },
            });

            await tx.emailOtp.create({
                data: {
                    userId: user.id,
                    otpHash,
                    purpose: "SIGNUP_VERIFY",
                    expiresAt: getOtpExpiry(),
                },
            });

            return user;
        });

        try {
            await sendOtpEmail(result.email, otp, result.name);
        } catch (emailError) {
            log.error(
                { requestId, userId: result.id, error: emailError },
                "OTP email failed to send after signup"
            )
        }

        log.info(
            { requestId, name: result.name, email: result.email },
            "User created, OTP sent for verification"
        )

        return NextResponse.json(
            {
                status: "success",
                requestId,
                message: "Account created. Check your email for the verification code.",
                data: { id: result.id, name: result.name, email: result.email },
            },
            { status: 201 }
        )
    } catch (error) {
        const { status, message } = handlePrismaError(error);
        log.error(
            {
                requestId,
                err: error instanceof Error
                    ? { message: error.message, stack: error.stack, name: error.name }
                    : String(error),
            },
            message
        )
        return NextResponse.json(
            { status: "fail", requestId, message },
            { status }
        )
    }
}
```
---
