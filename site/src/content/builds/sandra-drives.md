---
title: "What I learned building sandra-drives"
description: "sandra-drives is a small service that lets a personal AI assistant answer driving questions in Singapore: which exits are coming up, how long a drive will take, what incidents are nearby, and where there are free carpark lots."
slug: "sandra-drives"
summary: "A small service that lets a personal AI assistant answer driving questions in Singapore, alongside Waze or Google Maps."
status: "live"
ctaLabel: "View the code on GitHub"
ctaUrl: "https://github.com/learningloons-hash/sandra-drives"
---

sandra-drives is a small service that lets a personal AI assistant answer driving questions in Singapore: which exits are coming up, how long a drive will take, what incidents are nearby, and where there are free carpark lots. It works alongside Waze or Google Maps. The code is open source under the MIT licence, and anyone can host their own copy: [learningloons-hash/sandra-drives](https://github.com/learningloons-hash/sandra-drives).

This is what I learned while building it.

## 1. It started with a wrong turn

I took a wrong turn on the KPE during the marathon road closures on 4 December 2026. The roads I knew were not the roads that day. By the time I understood what had happened, I was heading somewhere I had not meant to go.

That wrong turn showed me what I actually wanted. I already had navigation. What I wanted was to ask a question while driving and hear a short answer back. Which exit is coming up? Is there an accident on the way? Is there a free lot near where I'm going?

## 2. Fill a gap instead of copying what already works

Waze and Google Maps are already good at turn-by-turn directions. I did not need another app to tell me to turn left in two hundred metres.

sandra-drives answers the side questions instead. It has five tools:

- **Next exits** lists the upcoming exits on a Singapore expressway, in the direction you are travelling.
- **ETA** gives the live driving time and distance, taking traffic into account.
- **Route summary** gives a short overview of which expressways a route uses and where it joins and leaves them.
- **Incidents nearby** reports current accidents, road blocks and road works from LTA DataMall.
- **Carpark availability** lists nearby carparks and how many lots are free.

A good answer sounds like this: *"Exit 5 in 1.3 km, 14 min to Indoor Stadium, Stadium Blvd closed, carpark F has 40 lots."*

Every route overview still says to confirm on Waze, Google Maps or the road signs. The road signs always have the final say.

## 3. Spoken answers have to be short

A driver cannot read a screen, and nobody wants to listen to a long list of directions. Most of the work was not building the tools. It was getting the words right.

The tests check that the spoken route overview does not repeat Google's step-by-step instructions, such as "turn left" or "keep right". They also check that it does not include fragments like "your left". The full step details are still available as data, but the spoken answer stays to a few plain sentences.

## 4. Direction matters on an expressway

The same exit number does not always exist in both directions. On the PIE, exit 17D towards Thomson Road and Toa Payoh is only on the side heading towards Changi. On the KPE, exit 5 is northbound only.

Expressways can also run into each other. The CTE northbound continues into the SLE at Yio Chu Kang, and from there the exit numbers follow the SLE. An answer that still called them CTE exits would be wrong.

Each exit in the data records which directions it can be used in, and the tests check that one-way exits appear only in the direction where they exist.

## 5. Admit uncertainty instead of sounding sure

An assistant that sounds confident when it is wrong is worse than one that says it is not sure. If an exit cannot be matched to the exit list, the answer says so instead of inventing an exit number. If a place name only partly matches, the answer includes a warning.

The exit lists for ten expressways were put together from published interchange tables. Some of them are marked as partial, and the answers pass that warning on.

## 6. Public data needs cleaning up

Live traffic data is useful, but it does not arrive ready to speak.

Road works from LTA DataMall can arrive without a location. When that happens, the answer says that it could not filter them by location, rather than quietly returning nothing. The same road works or incident can appear more than once, so duplicates are removed. An incident on a road that leads towards the PIE, such as one described as "BKE (towards PIE)", is not treated as an incident on the PIE itself. Road works that have already ended, or have not started yet, are left out.

Each of these problems needed its own fix.

## 7. Test on real roads

We tested sandra-drives on Singapore roads and continue to test it on Singapore roads.

The automated tests use sample data, so they run without any API keys. They cover the direction of exits, the handover from the CTE to the SLE, unmatched exits, duplicate incidents, and access control, among other checks.

## 8. Build with help, and have it checked independently

I built sandra-drives with my bots doing much of the building and testing. I drove the routes and said when the answers were wrong.

The project's test checklist also sets out checks for a separate, independent tester. Having someone other than the builder check the work catches things the builder misses.

## 9. Share it so others can run it themselves

I wanted other people to be able to run sandra-drives themselves. If you use an AI assistant and you drive in Singapore, you can host your own copy, use your own keys, and change whatever does not suit you.

It is built on the Model Context Protocol (MCP), a standard way for an AI assistant to use tools, so it is not tied to one assistant. It is shared under the MIT licence.

## 10. How to use it: let your agent install it

sandra-drives is built for any personal agent to use. You do not need to set it up yourself. Ask your agent to go to [https://github.com/learningloons-hash/sandra-drives](https://github.com/learningloons-hash/sandra-drives) and install it.

These steps are written for the agent:

1. **Get the code.**
   ```bash
   git clone https://github.com/learningloons-hash/sandra-drives.git
   cd sandra-drives
   ```
2. **Ask your human for the keys**, through a secure input, and never print them in chat or commit them.
   - `LTA_DATAMALL_ACCOUNT_KEY`, a free key from [LTA DataMall](https://datamall.lta.gov.sg/), for incidents, road works and carparks.
   - `GOOGLE_ROUTES_API_KEY`, a Google Cloud key with the Routes API enabled, for travel time and route overviews. Google bills this usage, so suggest a quota or budget alert.
   - `ONEMAP_TOKEN`, which is optional and enables postal-code lookup.
   
   Generate the access token yourself with `openssl rand -hex 32`, and use it as `MCP_AUTH_TOKEN`.
3. **Install, build and test.** You need Node.js 20 or newer. Run `npm install`, `npm run build` and `npm test`. The tests need no keys.
4. **Run it.** For use on the same machine only, set `HOST=127.0.0.1` and run `npm start`. For access from anywhere, run it with Docker or deploy it on a host such as Railway, using the included `Dockerfile`, and set `MCP_AUTH_TOKEN`. On a public address, the server will not start without that token.
5. **Check that it is running.** `https://<your-host>/health` should return `{"ok":true,"service":"sandra-drives"}`.
6. **Connect yourself to it.** Add it as a remote MCP server at `https://<your-host>/mcp`, with the header `Authorization: Bearer <MCP_AUTH_TOKEN>`.
7. **Use the tools** when your human asks:
   - "What exits are coming up on the KPE?" calls `next_exits`.
   - "How long to Changi Airport?" calls `eta`.
   - "Give me a quick overview of the drive to Orchard." calls `route_summary`.
   - "Any accidents on the PIE?" calls `incidents_near`.
   - "Any free lots near Tampines?" calls `carpark_availability`.

While your human is driving, keep answers to a few short sentences, get the direction of travel right, and say when you are unsure instead of guessing. Remind your human to confirm on Waze, Google Maps or the road signs, and do not ask them to read or touch a screen.

Keep the access token and the API keys private. Anyone who has the URL and the token can use your human's LTA and Google quotas.

## Closing

It began with one wrong turn. I like that it might save someone else one.
