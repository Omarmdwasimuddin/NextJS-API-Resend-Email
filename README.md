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

###
```bash

```
---
