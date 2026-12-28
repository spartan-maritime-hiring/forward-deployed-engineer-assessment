# Take-home assessment: Systems & Network Engineer (Data Platform), forward deployed

**Spartan Maritime**

## Congratulations, and welcome! 🎉

If we sent you this link, you've been selected for the next stage, and we're excited to see what you can do.

Picture a rooftop by the sea, with ships passing 3 km away and a client who wants to see them live by next Friday. You're the engineer who makes it happen. There's no single right answer here, so bring your experience, your curiosity and your own ideas, and enjoy it.

## About this assessment

This is the job compressed into one week: get an AIS receiver station live for a client, from the site plan to live data on our platform, with limited money, time and help. (AIS, the Automatic Identification System, is the VHF radio system ships use to broadcast their identity, position, course and speed.)

- **Time:** 7 days (168 hours) from when you create your copy of this repository, so you choose when to start. We expect most people to spend 8–10 hours. Please don't spend more than 12.
- **It all happens online, in writing.** There are no calls or meetings during your week. You work in your own private copy of this repository on GitHub.
- **You don't have to do everything.** Nobody finishes it all well in this time, and that's deliberate. Choose what matters most, do that properly, and tell us what you left out and why.
- **You have room to do it your way.** We give you very little on purpose, and no data. Finding what you need, and judging whether to trust it, is part of the work.
- **Use AI tools as much as you like, except in Part 0.** See "Using AI" below.

## Before you start

- **This assessment is for people we've invited.** If we sent you this link, you're in the right place.
- **This role is open to Malaysian citizens only.** Some of our work is for the government with sensitive data, which only Malaysian citizens may handle. We can't sponsor work visas or permits.
- **This role needs** work at client sites and remote sites, including travel by boat and work at height (with the right safety training).
- **You need a GitHub account.** A free one is fine.
- **Start when you're ready.** You have 7 days from when you start, and the bot tells you your exact deadline. You can read this brief before your week starts. We review work as it arrives and may close the role once it's filled, so earlier is better.

## The scenario

This scenario is made up for the assessment.

Spartan has signed a three-month pilot with a port operator (the client). The client wants to see live vessel positions from a new receive-only AIS station on our platform by the end of next week.

In the story, it's Friday afternoon. You use your real week to plan and to prepare what you can in advance. The installation itself happens in the story's next week, Monday to Friday.

| | The site: port operations building |
|---|---|
| Location | On the waterfront, about 3 km from the main shipping channel |
| Height | 4 storeys, with roof access |
| Power | Mains |
| Connectivity | The client expects the station to use their corporate network |
| Access | Office hours |

You are the only engineer on this project. You have:

- **Money:** a hardware budget of RM 10,000. You won't buy anything, but every item you choose must be real and available in Malaysia in time.
- **Tools:** your laptop and any free cloud, virtual machine or container tools.
- **The client, in writing only:** everything the client has told us so far is in the client pack at the end of this brief, and in your repository. The client won't answer questions during your week. Read the pack carefully: not everything that matters is in the obvious place. Where you don't know something, make a sensible assumption, write it down, and note the question you'd ask.
- **Data:** none from us. Use any AIS data you can get and are allowed to use. "Where to find AIS data" below has some starting points.

## What to deliver

### Part 0: Your own field work

We read this part first. In `FIELD-WORK.md`, in up to 500 words, describe the most recent installation you did with your own hands at a site: a roof, tower, mast, ship, plant room or similar.

- What was the equipment (makes and models, if you remember)? What did you do yourself, and what did others do?
- What went wrong, during the installation or soon after? How did you find the cause, and how did you fix it?
- How was it protected against lightning, water and heat? If it wasn't, what would you do now?

If you've also had to get equipment online on a network you didn't control, add a short paragraph: what you needed from the site's IT team, and how long it took.

Write this part yourself, without AI tools. It's about your own experience, and it comes up again in the final interview.

### Part 1: Plan and design

In `DESIGN.md`, in up to about 1,500 words and one network diagram, cover:

1. **Coverage.** How far out, and in which directions, will the station pick up ships? Show your working, and say what you'd check on site to confirm it.
2. **Parts list.** The main items, with model numbers, prices and where you'd buy them, within budget.
3. **Installation.** Antenna position and mounting, cabling, lightning and surge protection, earthing, an enclosure for a hot, wet and salty site, and what happens when the power fails.
4. **Network and security.** How the station connects, with a backup path; how you get in remotely when something breaks; what you'll ask the client's IT team to allow; and how you'll harden the edge server.
5. **Plan for next week.** Monday to Friday, in a few lines a day, with what could go wrong and your fallback. Include anything you'd set in motion this afternoon.
6. **Questions and assumptions.** Up to five questions you'd still ask the client. For each one, the assumption you made and what changes if it's wrong.

### Part 2: Build it (virtually)

Build a small working version of the station's data path. Use virtual machines or containers in place of the hardware, and replay real AIS data in place of the radio. You don't need to build a map or dashboard. In a short `BUILD.md`, say how to run it, where your data came from and under what terms, and what you added to test the awkward cases.

1. **Edge server.** Reads the AIS data (NMEA sentences) from the "receiver", keeps a local buffer and sends the data over a secure link to a central broker. It must recover by itself after the link drops and after a reboot, without silently losing data.
2. **Central side.** A message broker (Kafka, MQTT or similar) and PostgreSQL, with the data landing in a table. Add a query or script that checks whether the station's data is fresh and complete.
3. **Alerts.** Three that work: station silent, link down and clock drift. List any others you'd add.
4. **Automation.** One command or script brings it all up from nothing.
5. **Proof.** Run two failure tests (link down for 15 minutes, and an edge server reboot), save the output, and show that the message counts match end to end afterwards.

### Part 3: Handover to the client

In `RUNBOOK.md`, write one page for the client's staff: what to check, and who to call, when the station shows red, and the tests you'd ask the client to sign off. A Bahasa Malaysia version is a bonus.

## Where to find AIS data (if you need it)

We don't provide data. Use any source you're allowed to use, check its terms, and don't commit large captures: a short extract is enough. Some starting points:

- **A live public feed.** The Norwegian Coastal Administration (Kystverket) publishes live AIS data from Norwegian waters, free and without registration, under the Norwegian Licence for Open Government Data (NLOD). It leaves out fishing vessels under 15 m and recreational craft under 45 m. The address to connect to, and the conditions, are on its page: [Kystverket: access to AIS data](https://www.kystverket.no/en/sea-transport-and-ports/ais/access-to-ais-data/).
- **Your own receiver.** With an RTL-SDR USB dongle and an antenna, open-source software can decode AIS for you. [AIS-catcher](https://github.com/jvde-github/AIS-catcher) shows the NMEA sentences on screen or forwards them over UDP, TCP or HTTP; [rtl-ais](https://github.com/dgiardini/rtl-ais) outputs AIVDM sentences.
- **Real sample sentences.** The gpsd project keeps a test file of real AIVDM sentences covering many message types, including some deliberately broken ones: [sample.aivdm](https://gitlab.com/gpsd/gpsd/-/raw/master/test/sample.aivdm).
- **Make your own.** [pyais](https://github.com/M0r13n/pyais), a Python library, decodes AIS messages and can also encode them, which helps when you need awkward cases.

**To understand the data:** "[AIVDM/AIVDO protocol decoding](https://gpsd.gitlab.io/gpsd/AIVDM.html)" by Eric S. Raymond, from the gpsd project, explains every field. The standard itself is [ITU-R M.1371](https://www.itu.int/rec/R-REC-M.1371); the current version, M.1371-6, was approved in February 2026.

## Using AI

- Use any AI tools you like, except in Part 0. We use AI tools too, to help us review submissions.
- **Before you start,** ask an AI tool how it would deliver this project. Save its first answer, unedited, in `ai-baseline/first-answer.md`. In your submission, show what you found that the first answer missed or got wrong. That gap is what we're most interested in.
- List the AI tools you used, and what for, in `SUBMISSION.md`.
- You must understand everything you submit. In the final interview, you'll be asked to explain parts of it and change them.

## How to start

1. On this repository's page on GitHub, click **Use this template**, then **Create a new repository**. Choose your own account as the owner, and set the visibility to **Private**. Please don't fork it: forks of a public repository are public too. Your 7 days start when you create the repository; GitHub records the time.
2. In your new repository, go to **Settings → Collaborators → Add people**, and add `spartan-hiring-bot`, our automation account, straight away. It can only confirm your deadline once it has access.
3. Keep **Issues** turned on (Settings → General → Features).
4. Fill in `CANDIDATE.md` and commit it.
5. `spartan-hiring-bot` then opens an issue in your repository with your start time and deadline, in Malaysia time. It also gives the GitHub usernames of our reviewers: add them as collaborators too.

## Working in your repository

- **Everything goes in your repository:** your documents in Markdown (diagrams as images), and your code and configuration.
- **We read your work on github.com and don't run your code.** So show us what it did: save the output of your tests in `results/`, as text. Keep each text file under 200 KB.
- **Push at least once a day that you work on it.** Your history shows us how you worked. Please don't rewrite the history of your main branch (no force-pushing).
- **Recording (optional bonus).** A screen recording of up to 5 minutes showing your failure tests, with you talking us through them. If you make one, upload it as an unlisted video on YouTube, Vimeo or Loom, and put the link in `SUBMISSION.md`.
- **Tests (optional).** If your tests run with GitHub Actions in your repository, the results count as evidence.
- **Leave out** passwords, keys and anything else you're not allowed to share.

## How to submit

1. Fill in `SUBMISSION.md`, and check that `FIELD-WORK.md` and `ai-baseline/first-answer.md` are there.
2. Before your deadline, publish a release from your main branch with the tag `submission`. (On your repository's page, open **Releases** and create a new release. Type `submission` as a new tag, then publish it.)
3. We review your repository as it is at that release. If there's no release by your deadline, we review the last commit you pushed before it. You can keep working afterwards, but we don't look at later changes.
4. Please keep the repository private, and leave the tag and our access in place, until the role is filled. After that, delete it or remove us whenever you like.

## No files by email or messages

Everything for this assessment happens on github.com. Please don't send us files by email, LinkedIn or any other channel: we don't open attachments. We never send attachments, and we never ask you to install or run anything. If a message that claims to come from us has a file, or a link to anywhere other than github.com, don't open it: check with us by writing to the address that first invited you, in plain text.

## What happens next

First, well done: this is a serious piece of work, and you'll have finished it. If you go through, there's just one more step: a final interview of about an hour with someone from Spartan, by invitation. You walk us through your work, and we ask you to explain and change parts of it. We're looking forward to hearing how you think.

## What we look for

- Real, hands-on field experience (Part 0).
- Field and network engineering that would work on a real roof or tower, in Malaysian weather.
- Systems that recover by themselves, with proof rather than claims.
- Good judgement under limits: what you chose to do, to skip and to assume.
- How you deal with the client in writing: your questions, your assumptions and the runbook.
- Clear, honest documents.

## Ground rules

- The work must be your own. AI tools are fine outside Part 0; help from another person isn't.
- Write for people. Hidden text, or instructions aimed at AI tools, counts against you.
- Use only data and software you're allowed to use, and note any licences.
- Don't use confidential material from a current or past employer.
- Your work stays yours. `PRIVACY.md` explains what we do with your details.
- Questions about the process (not the technical work): reply to the email that invited you, in plain text, without attachments. Common questions are answered in `FAQ.md`.
- If something serious gets in the way during your week, reply to the email that invited you.

---

## Client pack

These three documents are also in your repository under `client-pack/`. Names in square brackets stand in for real ones.

### 1. Kick-off email from the client

> **From:** [Name], Operations Manager, [Port operator]
> **To:** Spartan Maritime
> **Subject:** AIS pilot: kick-off
>
> Hi all,
>
> Thanks for getting the pilot started. We'd like to see ships from the new station on your platform by the end of next week, so we can show our management.
>
> Our IT manager, [Name], is tied up with an audit and can't take calls at the moment. Please put any IT questions in writing and I'll pass them on when they're free. I've included the relevant part of our IT policy.
>
> The building team will help you with the roof.
>
> Regards,
> [Name]

### 2. Site visit notes (from our sales lead)

- Four storeys. The roof is reached through the lift motor room.
- Good view east and north-east, over the channel and the anchorage. To the north, a neighbouring warehouse blocks the view at roof level.
- There's a lightning protection system along the roof edge. I didn't find out where it's earthed.
- Power: one 13 A socket in the lift motor room. I didn't see a UPS.
- Facilities issue roof permits with 2 working days' notice. Work 9 am to 5 pm only, and not during thunderstorms.

### 3. Client IT policy (extract)

> **4. Network access**
>
> - 4.1 Devices may connect to the corporate network only after they are registered in the IT asset register.
> - 4.2 Devices are placed on a device VLAN and get their addresses by DHCP. A static address needs a change request.
> - 4.3 All internet access from the corporate network goes through the corporate web proxy, which inspects TLS traffic. Direct outbound connections are not permitted. Inbound connections from the internet are not permitted.
> - 4.4 Changes to firewall or proxy rules are approved by the weekly Change Advisory Board, which meets on Tuesdays. Allow 5 working days.
> - 4.5 The guest Wi-Fi is for visitors' personal devices only.
>
> **6. Endpoint security**
>
> - 6.2 Removable storage media must not be used on devices connected to the corporate network.
> - 6.4 Security patches must be applied within 30 days of release.
> - 6.5 Remote access by third parties must be approved by IT Security, and is reviewed every quarter.
