<p align="center"><img src="images/banner-en.png" alt="S/MIME Mail Signing"></p>

# S/MIME Mail Signing: showcase

**English** · [Tiếng Việt](SHOWCASE.vi.md) · [Back to README](../../README.md)

S/MIME signatures on the mail that WHMCS and HostBill send to your customers.

Download: [PowerPoint](smime-mail-signing-en.pptx) · [PDF](smime-mail-signing-en.pdf)

## From certificate to signed mail

| Before | With this project |
| --- | --- |
| WHMCS cannot sign mail, and its hook runs too early | A mail provider signs the finished message |
| The CA returns a bundle nobody can use directly | One script turns it into three checked files |
| The certificate expires unnoticed | Alerts 30, 14, 7, 3 and 1 day before |

## In the package

<img src="images/features-en.png" alt="Signing on send; Right sender only; Expiry alerts; Signing log; Diagnosis; Set-up scripts">

## How a mail gets signed

<img src="images/flow-en.png" alt="Certificate → Prepare → Install → Send">

## What each part is for

| Part | What it does |
| --- | --- |
| modules/mail/smimesmtp | WHMCS mail provider: SMTP with signing |
| modules/addons/smimemonitor | WHMCS addon: expiry alerts and the log |
| scripts/ | Prepare and check the certificate files |
| docs/en, docs/vi | Certificate, WHMCS, HostBill, troubleshooting |

## Order of work

1. Get an S/MIME certificate for the sending address
2. Run smime-setup.sh and store the files outside the web root
3. Install the WHMCS modules or enable the HostBill plugin
4. Send a test mail and look for multipart/signed

```bash
gh repo clone hitechcloudvn/smime-mail-signing
cd smime-mail-signing

# turn the CA's files into smime.crt, ca-chain.pem, smime-hb.key
./scripts/smime-setup.sh -p cert.p7b -k private.key \
  -w '<passphrase>'

# WHMCS modules
cp -r src/whmcs/modules/* <whmcs>/modules/

./scripts/smime-check.sh /etc/smime
```

## Keep in mind

- **A signature is not encryption.** Content stays readable along the way, it only cannot be changed unseen
- **One address per certificate.** Mail from other senders goes out unsigned
- **HostBill has no monitor.** Expiry checks there need a cron job, see the guide
- **Guard the private key.** A key inside the web root can be downloaded

## Deck preview

[<img src="images/deck-en.png" alt="Deck preview">](smime-mail-signing-en.pdf)
