---
title: "Play Store"
description: "Connect and configure Play Store with Gapex."
weight: 11
---

## Overview

This guide walks you through creating a Google Cloud service account, generating a JSON credentials file, and connecting it to your Google Play Console app so Gapex can read and reply to your app's reviews.

## Prerequisites

- A Google account with access to [Google Cloud Console](https://console.cloud.google.com)
- Access to [Google Play Console](https://play.google.com/console) as the account owner, or as a user who is allowed to invite users (**Admin**)
- Your app's **package name** (for example `com.company.app`)

---

## 1. Access Google Cloud Console

### Step 1: Open Google Cloud

Open your browser and go to [cloud.google.com](https://cloud.google.com).

![Open Google Cloud](/images/play-store/01-open-google-cloud.png)

### Step 2: Click Console

Click **Console** in the top-right corner of the page.

![Click Console](/images/play-store/02-click-console.png)

---

## 2. Create a Google Cloud Project

### Step 3: Click Select a Project

Click **Select a project** in the top navigation bar.

![Select a project](/images/play-store/03-select-project.png)

### Step 4: Click New Project

In the project selector dialog, click **New Project**.

![New Project](/images/play-store/04-new-project.png)

### Step 5: Enter Project Name

Enter a project name (e.g., `Gapex Play Store`) and click **Create**.

![Enter project name](/images/play-store/05-enter-project-name.png)

### Step 6: Select the New Project

Wait for the notification that the project has been created. Then click **Select a project** again and choose the project you just created.

![Project is being created](/images/play-store/06-project-creating.png)

---

## 3. Create a Service Account

### Step 7: Open IAM and Admin

On the welcome page, click **IAM and admin** under **Quick access**. If you do not see it, open the menu (☰) in the top-left corner and choose **IAM & Admin**.

![IAM and Admin](/images/play-store/07-iam-and-admin.png)

### Step 8: Open Service Accounts

In the left sidebar, click **Service accounts**.

![Open menu](/images/play-store/08-open-menu.png)

### Step 9: Click Create Service Account

Click **Create Service Account** at the top of the page.

![Create service account](/images/play-store/09-create-service-account.png)

### Step 10: Enter Service Account Name

Enter a name for the service account (e.g., `gapex-playstore`) and click **Continue**.

![Enter name](/images/play-store/10-enter-service-account-name.png)

### Step 11: Skip Optional Steps

You can skip the optional "Grant this service account access" and "Grant users access" steps. Click **Continue**.

![Continue](/images/play-store/11-skip-optional.png)

Then click on **Done**.

![Continue](/images/play-store/11-1-skip-optional.png)

### Step 12: Copy Service Account Email

You will see the service account listed. Copy the **email address** — you will need it later for Google Play Console.

![Copy email](/images/play-store/12-copy-service-account-email.png)

---

## 4. Generate Service Account Key (JSON)

### Step 13: Open Service Account Actions

Click the **three dots (⋮)** in the **Actions** column.

![Service account actions](/images/play-store/13-three-dot-actions.png)

### Step 14: Click Manage Keys

From the dropdown menu, click **Manage keys**.

![Manage keys](/images/play-store/14-manage-keys.png)

### Step 15: Click Add Key

Click **Add key**.

![Add key](/images/play-store/15-add-key.png)

Click **Create new key**.

![Add key](/images/play-store/15-1-add-key.png)

### Step 16: Select JSON and Create

Select **JSON** as the key type and click **Create**.

![Select JSON](/images/play-store/16-select-json.png)

### Step 17: Download JSON File

The JSON credentials file will be automatically downloaded to your computer. Keep this file safe — you will upload it to Gapex.

![Download JSON](/images/play-store/17-download-json.png)

---

## 5. Enable Google Play Android Developer API

### Step 18: Go to APIs & Services

In the left sidebar, navigate to **APIs & Services** → **Library**.

![APIs and Services](/images/play-store/18-apis-and-services.png)

### Step 19: Open API Library

You will see the API Library welcome screen. Click on the search bar.

![API Library](/images/play-store/19-api-library.png)

### Step 20: Search for Google Play Android Developer API

In the API Library search bar, type `Google Play Android Developer API`.

![Search API](/images/play-store/20-search-play-api.png)

### Step 21: Select the API

Click on **Google Play Android Developer API** from the search results.

![Select API](/images/play-store/21-select-play-api.png)

### Step 22: Enable the API

Click the **Enable** button.

![Enable API](/images/play-store/22-enable-play-api.png)

---

## 6. Add Service Account to Google Play Console

### Step 23: Open Google Play Console

Go to [play.google.com/console](https://play.google.com/console) and sign in.

![Open Play Console](/images/play-store/23-open-play-console.png)

### Step 24: Go to Users and Permissions

In the left sidebar, click **Users and permissions**.

![Users and permissions](/images/play-store/24-users-and-permissions.png)

### Step 25: Click Invite New Users

Click **Invite new users**.

![Invite new users](/images/play-store/25-invite-new-users.png)

### Step 26: Paste Service Account Email

Paste the service account email address you copied in Step 12.

![Paste email](/images/play-store/26-paste-service-account-email.png)

### Step 27: Set Permissions

Leave **Set access expiry date** unchecked. If you set a date, the connection stops working on that day.

Under **Permissions**, open the **App permissions** tab, click **Add app** and select the app you want to connect. Tick **Reply to reviews** and click **Apply**. No other permission is needed.

Click **Invite user** to add the service account.

### Step 28: Wait for the Permission to Apply

Google can take up to 24 hours to apply a new permission. If Gapex says the service account cannot read the app's reviews right after you invited it, try again later.

---

## 7. Connect to Gapex

Go to [app.gapex.ai](https://app.gapex.ai) and sign in to your account. Go to the **Accounts** section in the left panel, click **+ Connect account** and select **Google Play**. Enter the following information:

![Google Play connect form in Gapex](/images/play-store/28-connect-gapex.png)

| Field | Description | Where to find |
|-------|-------------|---------------|
| **Account name** | How the app appears in Gapex | Any name you choose |
| **Package name** | The app's identifier, like `com.company.app` | The `id=` part of your app's Google Play link: `play.google.com/store/apps/details?id=com.company.app` |
| **Service account key (.json)** | The key file of the service account | Step 17: the downloaded `.json` file. Click **Choose a .json file** and upload it unchanged |

After entering the information, click **Connect**. Gapex checks the key and the package name with Google before saving anything. If something is wrong, it tells you which field to fix.

---

## What happens next

After connecting, Gapex automatically starts the following processes:

1. **Review sync** — Play Store reviews appear in the Gapex dashboard.
2. **Review monitoring** — The system checks for new reviews about once an hour.
3. **AI suggestion system** — Gapex generates response suggestions based on review context.

---

## Troubleshooting

### "This is not a service account key file"
**Problem:** The uploaded file is an OAuth client file, an API key, or another file.
**Solution:** In Google Cloud → IAM & Admin → Service Accounts, open the service account, then **Keys** → **Add key** → **Create new key** → **JSON** (Steps 13–17). Upload the downloaded file unchanged.

### "Google did not accept this key"
**Problem:** The key has been deleted or disabled, or its service account no longer exists.
**Solution:** Create a new JSON key for the service account (Steps 13–17) and upload that file.

### "Google Play Android Developer API is turned off"
**Problem:** The API is not enabled in the Google Cloud project the key belongs to.
**Solution:** Enable it (Steps 18–22), wait a few minutes and try again.

### "This service account cannot read the app's reviews"
**Problem:** The service account was not invited in Play Console, has no **Reply to reviews** permission for this app, or the permission has not been applied yet.
**Solution:** Check Steps 23–27. If you have just invited it, wait up to 24 hours. The same error appears when the package name belongs to another Play Console account.

### "Google found no app with this package name"
**Problem:** The package name is wrong, or the app is in a different Play Console account.
**Solution:** Copy the package name from the `id=` part of your app's Google Play link. The app must be in the same Play Console account the service account was invited to.

### "Google is not responding right now"
**Problem:** Google is temporarily unavailable or is limiting requests.
**Solution:** Try again in a few minutes. Nothing was saved.

---

## Limitations

- **API Quota**: Google Play Developer API has daily quota limits for review replies.
- **Review Access**: Only reviews written or edited in the last 7 days are available through the API.
- **Reviews with text only**: Google's API returns only reviews that contain text. Ratings without a comment do not appear.
- **Service Account Scope**: The service account only has access to apps explicitly granted in Google Play Console permissions.
- **Reply Length**: Google Play review replies have a maximum length of 350 characters.
