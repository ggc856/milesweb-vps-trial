# MilesWeb VPS Trial: 7 Days or 30 Days, What Specs You Get, and What Happens to Your Server at Expiry

MilesWeb gives you a free VPS on its Starter specification: 1 vCPU, 4 GB RAM, 50 GB NVMe storage and 4 TB of bandwidth, with full root access, and its Indian site says you don't need to enter payment details to start. Two things decide whether that's useful to you. The trial length changes depending on which of MilesWeb's own regional sites you read (7 days on milesweb.com, 30 days on milesweb.in and milesweb.ae), and whatever you leave on the server is deleted at expiry if you don't upgrade. Both are spelled out below, along with what the paid plans cost afterward.

> **Quick verdict:** worth taking if you need a real KVM server for a build, a test run or a CI job and you accept that day 7 or day 30 is the deadline. Starter-spec hardware, root access, no card required on the Indian signup page, and no automatic charge when the trial runs out. Back up your work before the expiry date your account gets.
> 👉 [Start the MilesWeb VPS trial](https://my.milesweb.com/aff.php?aff=8575)

## How long is the MilesWeb VPS trial: 7 days or 30 days?

Both numbers appear on MilesWeb's own websites, so the honest answer is that it depends on which regional site your account is created under.

- **milesweb.com** (international): "a free 7 day trial on VPS servers", applicable to both Windows and Linux VPS plans. The same site's free cloud hosting page also says 7 days, described as "one week".
- **milesweb.in** (India): the Cloud VPS trial page says "your first 30 days cost ₹0", with no payment details required and no auto-charge at the end.
- **milesweb.in** free VPS page and **milesweb.ae** (UAE) free VPS page: 30 days, for both Windows and Linux.

There's a second wrinkle inside those pages. The .in and .ae free VPS pages answer "how to get free VPS server hosting?" with instructions to pay the sign-up amount and cancel within 30 days for a refund. That's the money-back guarantee being described as a trial. The Indian Cloud VPS page is the only one that states terms matching a genuine zero-cost trial: no payment details, no auto-charge, server removed at expiry.

Practical takeaway: expect **7 or 30 days depending on region**, read the cart page before you submit, and if the length is critical to your project, ask live chat which one applies to the account you're about to create. The trial page is at least explicit that a trial user gets 24/7 support, so you can ask before signing up rather than after.

👉 [Check the current trial terms before you sign up](https://my.milesweb.com/aff.php?aff=8575)

## What the free trial actually includes

MilesWeb states the trial runs on the same specification as its Starter plan, "not a cut-down demo". Here's the allocation:

| Resource | Trial allocation |
| --- | --- |
| CPU | 1 vCPU |
| RAM | 4 GB |
| Storage | 50 GB NVMe |
| Bandwidth | 4 TB |
| Access | Full root access |
| Operating system | Ubuntu, CentOS or Debian |
| Data centre | India plus other locations |
| Control panel | cPanel / Plesk / custom (confirm licensing at signup) |
| Support | 24/7, trial users included |
| SSL | Free certificate |

Two things here matter more than the spec sheet. First, root access is real, so you can install whatever stack you want instead of fighting a locked panel. Second, MilesWeb says the trial is not a sandbox and you're free to run a live website or application on it during the trial period. That's unusual for a free tier and it's the reason the trial is usable for an MVP launch or a client preview, not just for practice.

The underlying platform is KVM with dedicated CPU, RAM and bandwidth allocations. MilesWeb's pages claim no overselling and no noisy-neighbour sharing. Instant provisioning is another stated feature: the server comes up in seconds rather than the hours or days the marketing copy attributes to other hosts.

Windows is where the details get fuzzy. The .in and .ae free VPS pages say the trial applies to Windows and Linux plans, and the Windows side gets Administrator/RDP access. The detailed spec list on the Cloud VPS page names only three Linux distributions. If you specifically need a Windows trial, confirm it with support before you plan around it.

## What happens when the trial ends

This is the part most write-ups skip, and it's the part that costs people work.

**You will not be charged automatically.** MilesWeb states plainly that there is no auto-charge when the trial ends and no auto-billing afterward. You choose a paid plan or you walk away.

**Your server and its data are deleted.** In MilesWeb's own words, if you don't move to a paid plan, "we do remove the server and its data after expiry", and the company recommends backing up anything important first. Nothing is held in suspended limbo for you to reclaim later.

**You can upgrade mid-trial.** If the project outgrows 1 vCPU before the clock runs out, you can move to a paid plan at any point. MilesWeb says configurations carry over automatically, and the migration itself is handled through live chat or a ticket.

**The 30-day money-back guarantee is a separate thing.** It applies to paid plans, is described as no-questions-asked, and has nothing to do with the free trial. Several of MilesWeb's own FAQ answers blur the two, which is exactly how readers end up thinking they've signed up for a free month when they've actually paid upfront. Read the checkout page, not the FAQ prose.

👉 [Start the MilesWeb VPS trial on the no-card signup](https://my.milesweb.com/aff.php?aff=8575)

## Trial versus paid: what you give up

MilesWeb publishes a comparison between the free trial and its paid plans. On the trial you get fixed Starter-tier resources, standard support, no custom backups and no free migration. Paid plans add resizing up or down at any time, priority or dedicated support, custom backups and free migration of databases, files and mail.

One contradiction worth flagging: the UAE page's FAQ says its migration team will help you move an existing website onto the free trial. The comparison table says free migration is a paid-plan feature. If you're planning to bring an existing site across during the trial, ask support to confirm in writing before you rely on it.

## What MilesWeb VPS costs once the trial is over

Prices sit on different regional sites in different currencies, and the published Cloud VPS pages don't include a full tier table. Here's what is actually stated:

| Plan | What you get | Price | Billing | Link |
| --- | --- | --- | --- | --- |
| Free Cloud VPS trial | 1 vCPU, 4 GB RAM, 50 GB NVMe, 4 TB bandwidth, root access | ₹0 | 7 or 30 days by region | [Start the free trial](https://my.milesweb.com/aff.php?aff=8575) |
| Unmanaged Linux VPS | Entry Linux VPS, root access | from ₹599/mo | Monthly (India site) | [Check the Linux VPS price](https://my.milesweb.com/aff.php?aff=8575) |
| Unmanaged Windows VPS | Windows Server, admin/RDP access | from $13.50/mo | Monthly (international site) | [Check the Windows VPS price](https://my.milesweb.com/aff.php?aff=8575) |
| Windows VPS (India) | Windows Server | from ₹2,499/mo (the same page also shows ₹899/mo, unclear which tier each figure refers to) | Monthly | [Confirm the current Windows pricing](https://my.milesweb.com/aff.php?aff=8575) |

Two caveats you should carry into checkout. The Cloud VPS page runs a banner advertising up to 68% off, but the pages reviewed don't publish the discounted monthly figure or the tier ladder above Starter, so there's no reliable number to quote for Cloud VPS. And Indian list prices are commonly shown before 18% GST, so the invoice total will sit above the headline rate.

## Who the trial suits, and who should skip it

**Take it if** you need a box for a few days to test a deployment, run a CI/CD pipeline, stage a client site, or learn Linux server administration with root access. A 1 vCPU / 4 GB machine handles a small app, a database and a reverse proxy without drama, and the 4 TB of transfer won't be your bottleneck. The no-card signup on the Indian page means the downside is your own time.

**Skip it if** what you actually want is long-term free hosting. This is a trial with a hard stop and a data deletion at the end. Skip it too if you need a fully managed server where someone else handles patching and hardening, or if you won't realistically take a backup before expiry. Students and hobbyists tend to be fine; anyone running something a business depends on should start on a paid plan and treat the 30-day refund window as the safety net instead.

## FAQ

**Do I need a credit card for the MilesWeb VPS trial?**
The Indian Cloud VPS trial page says no payment details are required to begin, and the .com cloud hosting page repeats "no credit card required". Some regional FAQ answers describe paying upfront and claiming a refund within 30 days. Check which flow your region's checkout uses.

**Can I run a production website during the trial?**
Yes. MilesWeb explicitly allows live sites and applications on the trial server and describes it as a real-world test rather than a closed sandbox.

**Can I get a Windows trial?**
The .in and .ae pages say the trial covers both Windows and Linux plans; the detailed spec list only names Linux distributions. Ask support to confirm for your account.

**Can I upgrade before the trial ends?**
Yes, at any time. Configurations carry over to the paid plan, and the transfer is arranged through live chat or a ticket.

**What happens to my files if I don't upgrade?**
The server and its data are removed after expiry. Download a backup before the last day.

## Before you sign up

Match the trial to what you're actually doing. A two-day test or a CI job fits inside 7 days, so any region works and you can skip the negotiation. A project that needs a month of runway should be signed up through the Indian site, or confirmed with support first, because a 7-day account will expire in the middle of your build.

Two checks at checkout: the trial length shown in the cart for your region, and whether the invoice includes GST on top of the listed price. Neither is hidden, but both are easy to miss if you skim.

If the server proves itself and you want to keep it running, upgrading before expiry carries your configuration across and avoids a rebuild. If it doesn't, take your backup and let it lapse, since nothing charges automatically.

👉 [Start the MilesWeb VPS trial and check the terms for your region](https://my.milesweb.com/aff.php?aff=8575)
