---
date: 2026-12-29
title: Install the 7Targets Chrome extension and add leads
description: Add contacts from Lusha, Apollo or a spreadsheet, review follow-ups and check Dropped Leads in Gmail.
type: How-to
sidebar:
  - {id: install, text: Install and sign in}
  - {id: rows, text: Add selected rows}
  - {id: paste, text: Use Smart Paste}
  - {id: review, text: Review and schedule}
  - {id: gmail, text: Dropped Leads}
  - {id: download, text: Manual download}
categories:
  - How-To
---

**[Download 7Targets 1.8.5 ZIP]({{ site.baseurl }}/downloads/7Targets-1.8.5.zip)** for testing · [Manual installation instructions](#download)

## Install and sign in {#install}

1. Open [7Targets in the Chrome Web Store](https://chromewebstore.google.com/detail/7targets-extension/jdagdkmbgnecfjoilogkenbgonehpomi) in Chrome on your computer. Choose **Add to Chrome**, review the permissions and select **Add extension**.
2. Click the puzzle piece in Chrome's toolbar. Pin **7Targets Extension**, then click its icon to open the side panel.
3. Sign in with your 7Targets account. Use the same account you use at [solution.7targets.com](https://solution.7targets.com/).

**Only see Dropped Leads?** Check the version under Chrome → Extensions → Manage Extensions. The lead capture steps below describe version 1.8.5. The Store may still offer an earlier version.

## Add selected rows from Lusha or another table {#rows}

Open a contact list where you can see the details you want to use. Choose either method.

- **Checkboxes** — Check one or more visible rows. Right-click inside the table and choose **Add checked rows to 7Targets**.
- **Highlighted text** — Drag across the contact details, right-click the highlighted text and choose **Add to 7Targets**.

Look in the **7Targets Extension** submenu if Chrome groups the commands. Check that all intended contacts appear in the side panel. Some tables only load visible rows. If contacts are missing, try smaller batches or Smart Paste.

## Use Smart Paste {#paste}

1. Copy the visible details from a contact card in Lusha or Apollo. For multiple contacts, copy spreadsheet rows with column headings such as Name, Email, Phone, Company and Job title.
2. Click the 7Targets toolbar icon and choose **Add leads**. Under **Smart Paste**, choose **New draft** to add a contact or select an existing draft to fill in another detail.
3. Click the contact details box, paste with **Ctrl+V** on Windows or **⌘V** on Mac, then select **Preview contacts**.

If a provider copies only an email or phone number, paste each detail into the same draft. Hidden details stay blank. You can also open **Floating icon settings** to enable the draggable shortcut on supported sites. Chrome asks for site access when you enable it.

## Review and schedule follow-ups {#review}

Open **Edit details** for each draft. Check the name, email, phone, company and job title. Add context if needed. Select only the people you intend to contact.

Check the assistant and sequence, even when they are already filled in. Choose the start date and time in the displayed time zone or select **Start now**. Review the selected count before choosing **Start follow-up**. This action can initiate real outreach. To preview contacts only, stop before this step.

## Check Dropped Leads in Gmail {#gmail}

Open **Dropped Leads** in the panel. If you see **Stop scheduled checks**, leave it alone to keep your schedule running. To set up a new connection, select **Allow Gmail access**, choose the matching Google account and review the permissions. Authorization starts an initial check. Look for the **Dropped Leads** label in Gmail.

If authorization fails, verify that you installed the Store version and selected the right account. See the [illustrated Dropped Leads guide]({{ site.baseurl }}/how-to/how-to-identify-dropped-leads-using-7ts-chrome-extension/).

## Manual download for testing {#download}

[Download 7Targets 1.8.5 ZIP]({{ site.baseurl }}/downloads/7Targets-1.8.5.zip) · [Verify the SHA-256 checksum]({{ site.baseurl }}/downloads/7Targets-1.8.5.sha256)

Use a separate Chrome profile for testing. Extract the ZIP, open `chrome://extensions`, enable **Developer mode**, choose **Load unpacked** and select the folder containing `manifest.json`. Leave your existing installation in your usual profile.

This manual build does not update automatically. Its extension ID differs from the Store ID, so Google sign-in and Gmail authorization may fail. Use email and password for lead capture testing and the Store installation for Gmail.
