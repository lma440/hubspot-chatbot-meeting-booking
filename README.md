# HubSpot Chatbot That Books Meetings: Does the Native Bot Book in the Chat, What Do Starter and Pro Unlock, and When Is a Third-Party Agent Worth It? (Plan Table + Pre-Launch Checklist)

A HubSpot chatbot that books meetings runs on one of three mechanisms, and only one of them keeps the visitor inside the conversation.

The native **Meetings bot** shares a meeting link. The visitor leaves the chat, picks a slot on your HubSpot booking page, and the meeting lands on the contact record. Booking *inside* the chat needs either a Professional or Enterprise plan with if/then branching driving a Concierge-style flow, or a third-party agent that reads your meeting link availability through HubSpot's API.

Below is what each route actually requires, the plan gates that stop people mid-build, the meeting link settings that quietly break in-chat booking, and where CloseBot fits if you want the same booking behaviour on SMS and email as well as live chat.

> **Quick version**
> - Live chat only, happy to send a link: HubSpot's Meetings bot template, no extra plan needed.
> - Different visitors need different paths: Professional or Enterprise, because if/then branching isn't available on Starter or free.
> - Booking handled in the conversation, across live chat, SMS and email, with contact properties and lists updated as it goes: CloseBot. Free account to start, 7-day trial on Business and Agency.
>
> 👉 [Open a free CloseBot account and connect HubSpot](https://app.closebot.com/a?fpr=li87)

## CloseBot plans: what's published and what isn't

CloseBot shows three plans on its HubSpot Marketplace listing: Free, Business and Agency. Business and Agency both carry a 7-day free trial; Free requires no credit card. The listing's price block carries a note that partner pricing can change and that HubSpot doesn't take responsibility for it, and the amounts themselves aren't shown there. I'm not going to quote a monthly figure I couldn't confirm on CloseBot's own pricing page, so check the current number before you budget for it.

What is documented is the metering, and it matters more than the sticker price for anyone with steady inbound volume.

| Plan | Who it's for | Price and billing | Included volume | Start |
| --- | --- | --- | --- | --- |
| **Free** | Trying the builder; one-person operations with light volume | $0, no credit card | 100 AI message responses per month, then $0.08 per message; knowledge library capped at 1MB and can't be raised | [Start free](https://app.closebot.com/a?fpr=li87) |
| **Business** | Businesses running their own AI agents | 7-day free trial; current amount on CloseBot's pricing page | 500 AI message responses per month, ceiling can be raised monthly (higher ceilings get bulk pricing), overage billed per message at a 2x rate | [Start the Business trial](https://app.closebot.com/a?fpr=li87) |
| **Agency** | Agencies building agents for clients and rebilling usage | 7-day free trial; current amount on CloseBot's pricing page | Multi-portal management from one account; usage can be rebilled to client sub-accounts with your own markup | [Start the Agency trial](https://app.closebot.com/a?fpr=li87) |

One cost sits outside all three plans. CloseBot V2 requires your own Anthropic or OpenAI API keys, and the token costs those providers charge you are separate from the message fee. If you're forecasting spend, that's a second line item, not a rounding error.

## What HubSpot's own chatbot can and can't do

HubSpot's rule-based chatflow is built under Service > Chatflows. You pick a template or start from scratch, then assemble actions: ask a question, set a property, look up a knowledge base article, book a meeting. Each action can take conditional logic.

The template list, and what each one costs you in plan terms:

| Template | What it does | Plan requirement |
| --- | --- | --- |
| Start from scratch | Build your own flow from bot actions | None noted |
| Qualify leads bot | Collects visitor details and reason for visiting | None noted |
| Meetings bot | Shares a meeting link so the visitor can book time | None noted |
| Tickets bot | Collects a support query and creates a ticket | None noted; needs permission to edit tickets |
| Concierge bot | Routes visitors to knowledge base search, a live team member, or a meeting | Service Hub Professional or Enterprise |
| Knowledge base and support bot | Shares articles, then offers your team or a ticket | Service Hub Professional or Enterprise |
| Offline bot | Routes chats during business hours, collects email when you're away | Sales Hub or Service Hub Professional and Enterprise |

**The gate that decides everything is branching.** On Starter and free you cannot add if/then branches to bot actions. Branches by answer, by contact property, or by team availability are Professional and Enterprise only. Without them every visitor walks the same script. A single-path Meetings bot is genuinely fine when you have one offer and one calendar. It can't send enterprise enquiries to a solutions engineer while self-serve signups go to a general booking link.

Two smaller things that stop a launch cold: a site not hosted on HubSpot needs the HubSpot tracking code installed or the widget never appears, and anyone a chat gets routed to must hold an assigned Sales seat or Service seat.

## Three ways a chat ends in a booked meeting

**1. Send a link.** HubSpot's own description of the Meetings bot is that it shares a meeting link so a visitor can book time with you or your team. Book a meeting is also available as a standalone bot action alongside ask question, set property and knowledge base lookup. The visitor leaves the chat for the HubSpot booking page.

**2. Route to a booking option.** The Concierge bot, on Service Hub Professional or Enterprise, presents choices: search the knowledge base, talk to a person, or book a meeting. That's a smarter handoff, but the booking itself still happens on the meeting link.

**3. Let an agent read availability and write the meeting.** Agents built on HubSpot's API connect through OAuth, pull open slots from a meeting link, show them in the chat, take the visitor's name and email, and create the booking. The meeting appears on the contact timeline and on the link owner's connected calendar.

Route 3 has prerequisites that are easy to miss, and they're documented by the tools that implement it:

- **HubSpot Professional or above.** The permission that reads meeting link availability isn't available on Free or Starter, so the connection simply can't be authorised.
- **A meeting link that exists, owned by someone with a calendar connected.** Otherwise the booking has nowhere to land.
- **A link that asks only for name and email.** Custom questions on the meeting link aren't asked in the chat, so any required custom question has to be made optional. The consent checkbox needs turning off for the same reason.
- **Awareness of duration and email validation.** Links offering several durations get booked at the shortest one. HubSpot rejects an address it can't accept, and the agent has to relay the reason so the visitor can try another.

If you're on Free or Starter and want in-chat booking through a third-party agent, confirm it with the vendor before you build anything. HubSpot's meeting-link permission is the constraint, not the agent.

## What CloseBot does, and what it doesn't fix

CloseBot's Marketplace listing positions it as agentic lead qualification and booking, fully synced with HubSpot's conversation channels. Concretely:

- **Channels beyond live chat.** SMS, email and Facebook Messenger sit alongside live chat, which is the difference from a chatflow widget that only lives on your website.
- **Booking, rescheduling and cancelling.** The agent checks your connected calendar for open slots, offers times conversationally, creates the event once availability lines up, and uses the contact's timezone when your CRM has one. If the calendar has nothing open, it can tag the contact so someone notices.
- **Contact properties and lists updated mid-conversation.** The listing states the AI updates HubSpot properties and lists while it chats, with actions showing in the activity feed. All contact data stays in HubSpot; CloseBot receives updates via app webhook events and writes back through the HubSpot API.
- **Scoping by list and channel.** You can limit it to contacts not on a specific list, such as newsletter subscribers, or run it only on Live Chat.
- **Drag-and-drop builder with a Testing Portal.** Before going live you can preview how the AI responds and which properties, lists and calendars it will touch. Routing rules can differ by source (referral versus paid ads) or by intent.
- **Persona A/B testing and Smarter FAQ.** You can test different AI personas, and the agent flags questions it couldn't answer so you supply the answer once and it can follow up with that lead.
- **Follow-up cadences.** Up to four per job flow, each with its own timing and instructions, with the cadence resetting when a lead replies and sending windows respected.
- **Multi-account management.** One CloseBot login across multiple HubSpot portals, which is the Agency use case.
- **Fast connection.** The listing claims HubSpot connection in 30 seconds or less, and a free account with no credit card.

What it doesn't fix is your meeting link. If the link has required custom questions or a consent checkbox, or the owner has no calendar connected, the booking will still fail. Fix the link first, then build the agent.

👉 [Compare CloseBot's plans and current pricing](https://app.closebot.com/a?fpr=li87)

## Which setup fits your situation

**You only run live chat and the goal is to hand over a booking link.** HubSpot's Meetings bot template does this at no extra plan cost. Adding a paid third-party agent here buys you very little.

**You need different conversations for different segments.** You're into Professional or Enterprise territory either way, because branching is the mechanism. Compare the HubSpot upgrade against a CloseBot subscription on volume: at 100 free AI messages a month you can test a real flow before committing.

**Inbound arrives on SMS and email too, and you want the CRM updated without a human retyping.** That's the gap a website chatflow doesn't cover. CloseBot's cross-channel scope plus automatic property and list writes is the part that saves hours rather than seconds.

**You manage several HubSpot portals.** Agency plan, one login, per-client agents. The rebilling of usage and token costs to sub-accounts is the feature that makes the economics work for a retainer model.

**You're on HubSpot Free or Starter.** Start with the native Qualify leads or Meetings bot on a single path. Anything involving branching or API-level booking needs a plan upgrade on the HubSpot side regardless of which vendor you pick.

## Pre-launch checklist

Run through this before switching anything on. Each item has bitten somebody.

1. **Tracking code on non-HubSpot pages.** No code, no widget.
2. **Mobile exclusion rule.** There's no mobile toggle. If you don't want the chat on phones, add an exclusion rule rather than assuming a setting exists.
3. **Deep link for email and landing pages.** Appending `#hs-chat-open` to a page URL opens the widget automatically on load.
4. **Test without going public.** Target the chatflow at a URL with `?test_chat=true` so real visitors don't see it.
5. **Display triggers.** Exit intent, time on page, scroll depth. HubSpot recommends at least 5 seconds on page for time-based triggers.
6. **Session timeout.** It resets the conversation after a visitor stops replying, but not when they've reached the last step.
7. **Multiple chatflows.** Priority between them doesn't account for whether a team is online, so overlapping targeting can surface the wrong one.
8. **Seats.** Anyone receiving a routed chat needs an assigned Sales or Service seat.
9. **Field validation.** Date, email, phone, mobile phone and website URL properties reject badly formatted answers and block the flow. First and last name get no validation at all, and the builder has no native way to reject digits. Collect names with a form if you need regex rules.
10. **Minimised widget.** Once a visitor minimises the chat, a 24-hour cookie keeps it from popping open again across pages and flows.

## FAQ

**Can HubSpot's own bot let a visitor pick a time inside the chat?**

HubSpot documents the Meetings bot as sharing a meeting link so the visitor can book time with you or your team. Plan for the handoff to the booking page. Anecdotal claims about in-chat time selection when a link only asks for name and email aren't described in HubSpot's documentation, so don't design a flow that depends on it.

**Can I add if/then branches on Starter?**

No. Conditional branching in bot actions is Professional and Enterprise only. On Starter and free, every visitor follows one script.

**What does CloseBot's free account actually include?**

An account with no credit card, 100 AI message responses per month, a 1MB knowledge library that can't be expanded, and $0.08 per message beyond the cap. CloseBot V2 needs your own Anthropic or OpenAI API key, and those token costs are billed by the provider.

**Do I need HubSpot Professional for a third-party booking agent?**

For anything that reads meeting link availability through HubSpot's API, yes. That permission isn't offered on Free or Starter, which is why booking tools document a Professional-tier requirement.

**Who can receive a chat that gets routed to a person?**

Only users with an assigned Sales seat or Service seat. Live chat distribution can be load balanced, round robin or random, and "assign to available users only" is on by default. If nobody is available the chat goes unassigned, unless you've set it to hand off to HubSpot's AI customer agent.

## The decision, in one pass

One calendar, one offer, live chat only: build the Meetings bot template and stop there. You'll spend nothing and the visitor gets a working booking page.

Multiple segments, a real qualification script, and a willingness to upgrade HubSpot: get branching, then decide whether the conversation needs to leave your website. If it does, or if you're tired of copying answers into contact properties by hand, a CloseBot free account with 100 messages a month is enough to find out whether the agent handles your actual objections.

Two things to confirm before you enter a card: the current Business and Agency amounts on CloseBot's own pricing page, since the Marketplace listing doesn't display them and notes that partner pricing changes, and what your monthly AI message volume looks like once the 500-response ceiling on Business is in play. The overage rate is 2x, which is fine for a spike and expensive as a permanent state.

👉 [Start with CloseBot's free account, or take the 7-day Business trial](https://app.closebot.com/a?fpr=li87)
