# Software Packaging Limited

**Free, open-source software on USB, ready to use.**

This repository is the public information point for USB sticks sold by Software Packaging Limited. If you scanned the QR code on your insert card, you are in the right place.

Here you will find, for every product and version we sell:

- what is on the stick and where it came from
- the licence for each program
- the source code, or exact directions to it
- the checksum, so you can confirm your copy is genuine
- whether that version still receives security updates

---

## Find your product

Open the [`products`](https://github.com/softwarepackaging/Public-Drive/tree/afbf8a95bcc557f274f62575036f16aa452af38a/Products) folder, then the folder for your product and version. For example:

```
products/
  libreoffice/
    24.8.4/
      README.md      ← start here
      LICENCES/      ← full licence texts
      SOURCE.md      ← where to get the source code
```

The product name and version are shown as the drive name when you plug your stick in.

---

## The software is free

Every program we sell is free and open source, and you can download it yourself from the official website listed in each product folder. When you buy from us, you are paying for the USB stick, preparing and testing it, packaging and postage — not for the software.

**This is an unofficial copy.** Software Packaging Limited is not connected with, endorsed by or supported by the projects whose software we distribute. All product names and trademarks belong to their owners. We distribute the software exactly as published by each project, without changes.

---

## Source code

For software under the GNU GPL and other copyleft licences, each product folder gives the complete source code or exact directions to it.

**Written offer:** We will supply the complete corresponding source code for any software we have sold, on request, for at least three years after we last sold that version, for no more than the cost of the media and postage. To request it, email **[contact email]** or send us an eBay message, giving your eBay order number or the product and version.

---

## Bootable sticks and Secure Boot

Some of our bootable sticks use a boot menu tool. On computers with Secure Boot turned on, the first time you start from the stick you may see a blue **"Verification failed"** or **"Security Violation"** screen. This is a one-off step:

1. Press **OK**, then choose **Enroll key from disk**.
2. Select the stick's small boot partition, then the `.cer` key file on it.
3. Choose **Continue**, then **Yes**, then **Reboot**.

The stick will then start normally on that computer. The product folder's README says if your stick uses this method.

---

## Check your stick is genuine

Each product folder lists the SHA-256 checksum of the official files. On Windows, open PowerShell and run:

```
Get-FileHash "E:\filename" -Algorithm SHA256
```

replacing `E:\filename` with the file on your stick. The result should match the checksum in the product folder.

---

## Help, privacy and complaints

- **Help with your stick:** send us an eBay message from your order.
- **Privacy:** see our [privacy notice](https://github.com/softwarepackaging/Public-Drive/blob/472832801a34455301644bfcc28868f6ad6c29a5/PRIVACY.MD), which also explains how to make a data protection complaint.
- **Licensing of this repository:** see [LICENSE.md](https://github.com/softwarepackaging/Public-Drive/blob/main/LICENSE.MD)

Software Packaging Limited · Registered in England and Wales · Company no. 17625036
