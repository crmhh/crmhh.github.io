---
layout:     post
title:      "Controlling Private Access Sessions: Sign-in Frequency and Universal CAE"
subtitle:   "What each of them improves, how they divide the work, and why Private Access needs both."
date:       2099-01-01
draft:      true
author:     "Chris Brumm"
URL:        "/2026/11/Sign-in-Frequency-and-CAE-on-Private-Access/"
tags:
    - Entra
    - Global Secure Access
    - Entra Private Access
    - Continuous Access Evaluation
    - Conditional Access
categories: [ Global Secure Access ]
---

There are a couple of interesting new security features in Global Secure Access that focus on verifying the eligibility of network access continuously, after the initial login. GSA now supports device signals in Universal Continuous Access Evaluation (CAE), generally available since 30 October, and the sign-in frequency control, available since 1 November and still in preview.

With these two features we are now able to use identity controls to restrict network connections to legacy applications far more tightly than a VPN concentrator ever could. We can enforce a re-authentication requirement per application that is checked at least once every five minutes, and we can revoke and re-validate network access when a user's device falls out of compliance.

In this blog post I want to look at why these features matter and how the two work together.

## Two controls on one access token

In Private Access, access to a private application needs an access token. That is also why [a DNS lookup can trigger an MFA prompt](https://chris-brumm.com/2026/07/When-DNS-Lookups-Trigger-MFA/).

Both features are tied to that token:

| | Sign-in frequency | Continuous Access Evaluation |
|---|---|---|
| Question | Has enough time passed? | Has something changed? |
| Direction | proactive — refuses to reuse a token past an age | reactive — invalidates a token that is still within its lifetime |
| Acts at | the creation of a **new network connection** to a specific app | token **use**, after issuance |
| Mode | **pulled** — the time since auth is only checked at a new connection attempt | **pushed** — an event revokes the token and GSA terminates the session |
| A network connection already established | **never checked again** — measured >2 h, no prompt | **ended** — usually below 10 minutes after the event, depending on the number of traffic forwarding profiles (see below) |

| ![Picture 1: sign-in frequency and Universal CAE on the same access token](/post/2026/Sign-in-Frequency-and-CAE-on-Private-Access/images/sif-vs-cae-timeline.svg) |
|:--:|
| *Picture 1: the same access token, checked at two different moments.* |

## Every time strict and the five-minute window

At the same time as the GSA support for sign-in frequency every time, a new control also arrived in Conditional Access: **Every time strict (preview)**. Microsoft's [configuration guide](https://learn.microsoft.com/entra/global-secure-access/how-to-configure-sign-in-every-time) says this about the control:

> Select **Every time strict (preview)** for Global Secure Access private applications. The **Every time strict (preview)** control supports the 5-minute enforcement in Global Secure Access. The **Every time** option only works when access tokens expire, which would mean that the user will be re-authenticated only once every 60-90 minutes, upon expiration of the access token.

That also answers what an existing **Every time** policy does on a private application: it still applies, but only when the access token expires, so the user re-authenticates every 60 to 90 minutes instead of every five minutes. If you have such a policy in place, you should change it to the new control.

`Every time strict` is a new control that can be used independently of GSA. Microsoft lists as examples of the intended use cases applications that require a completely new authentication every time sensitive data is accessed, like electronic prescriptions or payment authorizations. They also explicitly point out that this feature shouldn't be used across the board, but only for selected apps. Office 365 applications are explicitly named as unsupported.

However, there is one detail that you'll only notice if you compare the "Conditional Access" page with the "Global Secure Access" page: the control itself checks whether at least **ten seconds** have passed since the last authentication, while Global Secure Access session management uses a **five-minute reauthentication window** per application. **In plain terms, this means that with GSA we only get the five-minute window.**

Microsoft has documented this example: a user authenticates at 09:01:15, closes the terminal at 09:01:55, reopens it at 09:03:45 and is *not* prompted. At 09:10:34 they are, because more than five minutes have passed since 09:01:15. Note that the relevant timestamps are from the sign-in instead of the connection.

From the observations in my lab I can confirm that there were prompts for connections opened a little over five minutes after the sign-in, logged with the error `70043` — but no prompts and no log entries in Entra at all for connections opened inside the five-minute window. GSA is evidently checking this time by itself, without asking Entra at that moment.

## Who actually enforces the five minutes

This part was the most instructive for me, and I was on the wrong track for quite a while, because I assumed that sign-in frequency is enforced by Entra in this case as well.

What matters is how long ago the user last authenticated. Entra marks the token, GSA reads that value and enforces it itself: when a new connection to an application is built and the last authentication is more than five minutes old, GSA requires a re-authentication — per application.

> 💡 Compared to other use cases in Conditional Access, GSA handles the enforcement of sign-in frequency differently, since GSA is not obtaining a fresh access token for new connections in an app it already has a token for. Instead of this, GSA is checking the token that Entra marked.

The [configuration guide](https://learn.microsoft.com/entra/global-secure-access/how-to-configure-sign-in-every-time) says it plainly:

> This feature is triggered when a new network connection is established to the protected private application. It doesn't guarantee a fresh prompt for every command, transaction, or patient record.

The [Conditional Access page](https://learn.microsoft.com/entra/identity/conditional-access/concept-session-lifetime) says it from the other side:

> Global Secure Access application session management uses a **five-minute reauthentication window**.

It follows that a session already in progress is not re-evaluated, because it is simply not a new connection. Microsoft's [configuration guide](https://learn.microsoft.com/entra/global-secure-access/how-to-configure-sign-in-every-time) also gives us a hint about this when it tells us to ensure that all connections are closed in order to test the five-minute window: *"ensure that the application process which initiated the connection is completely closed (this ensures that the network flow is terminated)"*. I measured this against the shipped control: an established RDP session stayed up for **more than two hours** — more than twenty times the length of the window — without any prompts.

In addition I learned that the authentication frequency requirement is enforced **per application**, not per application segment. A connection to a host in a different segment of the same application will not be prompted within the time window. In my lab I saw a prompt for a connection to a target in a different app 42 seconds after that authentication, while a target in the same app connected silently. This is an important point, and one more reason to publish applications granularly instead of bundling hosts into one.

In my lab the whole re-authentication took between 25 and 29 seconds, but that depends heavily on which authentication methods the user has and on whether they were expecting the prompt.

| ![Picture 2: the sign-in log beside a running session, with nothing in it](/post/2026/Sign-in-Frequency-and-CAE-on-Private-Access/images/signin-log-empty-while-session-runs.png) |
|:--:|
| *Picture 2: how long a re-authentication takes, and that nothing follows for the next two and a half hours.* |

Sign-in frequency controls the initiation of connections, while CAE reaches into connections that already exist, within minutes of the event. This means that re-authentication is no replacement for CAE.

| ![Picture 3: what sign-in frequency reaches on an RDP session, and what it does not](/post/2026/Sign-in-Frequency-and-CAE-on-Private-Access/images/rdp-session-sif-vs-cae.svg) |
|:--:|
| *Picture 3: the impact of sign-in frequency on new and existing sessions.* |

Microsoft [now documents](https://learn.microsoft.com/entra/global-secure-access/how-to-configure-sign-in-every-time) one more consequence:

> Windows devices joined to an on-premises domain periodically check in with a domain controller, which may trigger a sign in frequency related authentication prompt without an explicit user action.

That is Microsoft's own argument for [per-app segmentation](https://chris-brumm.com/2026/08/Private-DNS-Suffix-and-Segment-Hygiene/) instead of a broad Quick Access configuration. On Quick Access the control also applies to name resolution.

The practical consequence for a hybrid environment is to publish these as two applications. The one that carries domain controller services should not get sign-in every time, because the periodic check-ins of every domain-joined Windows device run through it. The administrative access to a domain controller, RDP for example, can be its own application, and there the control fits well — the administrator gets the prompt, and nobody else notices.

## Supported clients, and what happens to the others

At the moment, sign-in every time on GSA is only available for Windows clients from version [**2.34.222**](https://learn.microsoft.com/entra/global-secure-access/concept-private-access-sign-in-every-time) on. Older Windows clients and all other systems are blocked when the control is enforced for them. So it is important to decide which behaviour you want for those systems, and to exclude break-glass accounts, for example.

The key to adjusting that behaviour is the [**Device platforms** condition](https://learn.microsoft.com/entra/identity/conditional-access/concept-conditional-access-conditions#device-platforms), and we have these two options:

| Approach | What you get |
|---|---|
| Scope to Windows | macOS, iOS and Android "aren't subject to this policy and can connect if their other access requirements are satisfied" — the application stays reachable from those platforms, without the step-up |
| Leave platforms unscoped | those devices are blocked |

So we have a fail-open or a fail-closed option, and both carry their own risks.

With the first option, a look at the policies can suggest that the measure is effectively implemented. The gap only shows on a closer look at the conditions, or in the logs, where those sign-ins carry the status **Not applied**. The second option carries the risk of locking out individual users or devices.

Which one you want depends heavily on your use case and your implementation strategy. For me this has a parallel to the use of Quick Access: whether you want a gentle rollout, or strong controls early on.

Both variants share a risk that is not entirely obvious, but very relevant in practice: **outdated Windows clients**. The reason is that the Device platforms condition only distinguishes operating systems, not client versions.

To prepare the implementation, Microsoft recommends Report-only mode in Conditional Access and an evaluation of the traffic logs, for which I have Query 6 and Query 7 below. I am sceptical about the first one, since Report-only tells you which users a policy would hit, not which client version they are running.

Interestingly, Universal CAE has the same version dependency and resolves it as a fail-open: it needs the Windows client **1.8.239.0 or later**, and on other platforms it simply *"[uses regular access tokens](https://learn.microsoft.com/entra/global-secure-access/reference-current-known-limitations)"*.

For both features, it makes perfect sense to keep the clients up to date, and that's now much easier than it used to be: Since its release in November, the Windows client can update itself via [Windows Update](https://learn.microsoft.com/entra/global-secure-access/reference-windows-client-release-history), provided it is already running version **2.31.125** (x64) or **2.32.294** (Arm64). Older clients still require a manual update to reach this version, and the mechanism can be disabled on a per-device basis.

## Seeing it in your own tenant

In this section I collected a few examples and insights from the logs that seem useful to me and might help you.

**Catching a sign-in frequency event.** To evaluate the sign-ins I use `EntraIdSignInEvents`. In my environment a prompt first shows up as four events with the error code **70043** at the token endpoint, because the token refresh fails, and then with the error code **70046** at the authorize endpoint, because the client now switches to an interactive sign-in. So it is important to filter for both in our query. That is easy to miss, because the [canonical AADSTS reference](https://learn.microsoft.com/entra/identity-platform/reference-error-codes) lists only `70043`. For `70046` the only description Microsoft publishes is the one the error lookup service returns for [`login.microsoftonline.com/error?code=70046`](https://login.microsoftonline.com/error?code=70046).

```kusto
let ErrorCodes = externaldata(code: long, Message: string)
    ['https://raw.githubusercontent.com/f-bader/EntraID-ErrorCodes/main/EntraIDErrorCodes.json']
    with (format='multijson');
EntraIdSignInEvents
| where Timestamp > ago(7d)
| where Application startswith "ZTNA Network Access Client"
| where ErrorCode in (70043, 70046)
| mv-apply d = parse_json(AuthenticationProcessingDetails) on (
    where tostring(d.key) == "Is CAE Token"
    | project CaeToken = tostring(d.value)
  )
| extend code = tolong(ErrorCode)
| join kind=leftouter ErrorCodes on code
| project Timestamp, AccountUpn, ResourceDisplayName, EndpointCall, ErrorCode, Message, CaeToken, CorrelationId
| order by Timestamp asc
```

| ![Result of Query 1: the prompts of the Private Access client in EntraIdSignInEvents](/post/2026/Sign-in-Frequency-and-CAE-on-Private-Access/images/query-1-result.png) |
|:--:|
| *Query 1: the prompts of the Private Access client, with the error messages joined in.* |

> 💡 The error messages in that query do not come from the log, they come from [Fabian Bader's list of Entra ID error codes](https://cloudbrothers.info/en/entra-id-azure-ad-signin-errors/), published as JSON in [f-bader/EntraID-ErrorCodes](https://github.com/f-bader/EntraID-ErrorCodes) and joined in with those first two lines. The messages are templates, so the placeholders `{issueDate}` and `{time}` stay literal — those values are not in the log either.

If you now want to group the events that belong to one prompt, `CorrelationId` is the wrong choice, because that id covers far more than the single prompt: in my tenant 84 of these rows carried only **four** values, one of them spanning four hours and several unrelated re-authentications. `RequestId` and `UniqueTokenId` would be the alternatives, but they do not help here either, since they are issued per request and every row carries its own. They are the right columns for counting and for dropping duplicate rows — I have seen the same `70046` twice under an identical `UniqueTokenId` — but they group nothing. What really helps is grouping by time: the rows of one prompt arrive within about twenty seconds, and the next prompt is at least half a minute away.

This query gives one row per re-authentication, with the number of token requests it took to get through.

```kusto
EntraIdSignInEvents
| where Timestamp > ago(7d)
| where Application startswith "ZTNA Network Access Client"
| where ErrorCode in (70043, 70046)
| distinct Timestamp, AccountUpn, ResourceDisplayName, EndpointCall, ErrorCode, UniqueTokenId
| order by AccountUpn asc, ResourceDisplayName asc, Timestamp asc
| extend Gate = row_window_session(Timestamp, 1h, 30s,
      AccountUpn != prev(AccountUpn) or ResourceDisplayName != prev(ResourceDisplayName))
| summarize Requests = dcount(UniqueTokenId), Codes = make_set(ErrorCode),
            Start    = min(Timestamp),
            Seconds  = datetime_diff('second', max(Timestamp), min(Timestamp))
    by Gate, AccountUpn, ResourceDisplayName
| order by Start asc
```

| ![Result of Query 2: one row per re-authentication gate](/post/2026/Sign-in-Frequency-and-CAE-on-Private-Access/images/query-2-result.png) |
|:--:|
| *Query 2: one row per re-authentication. `Seconds` covers the log entries of one gate, not the time the user needs for the prompt.* |

> 💡 If you can't use the Defender XDR table, use `ResultType` in `SigninLogs` and `AADNonInteractiveUserSignInLogs`, because a big part of the communication is non-interactive and can only be seen there.

Note that with these queries you only see prompts, and no successful sign-ins or token issuance. For debugging it often makes sense to use a much coarser filter, so that you can tell the difference between a Conditional Access policy that was not applied and a request that never happened.

```kusto
EntraIdSignInEvents
| where Timestamp > ago(1h)
| where Application startswith "ZTNA Network Access Client"
| project Timestamp, AccountUpn, DeviceName, ResourceDisplayName, LogonType, ErrorCode, UniqueTokenId, SessionId
| order by Timestamp asc
```

| ![Result of Query 3: all sign-ins of the client, including the successful ones](/post/2026/Sign-in-Frequency-and-CAE-on-Private-Access/images/query-3-result.png) |
|:--:|
| *Query 3: all sign-ins of the client, without a filter on error codes.* |

> 💡 A side observation from looking at the logs: as with sign-in frequency, GSA goes its own way for CAE as well. The tokens for Private Access show up in `AuthenticationProcessingDetails` with `Is CAE Token` **false**, and they carry an ordinary access token lifetime of 60 to 90 minutes instead of the long one a CAE-capable token would get. You can see that in Query 4 against the network logs below.

**Watching a token get reused.** Even with sign-in frequency every time configured, one token is used for several connections — that is what the five-minute window allows. In the `NetworkAccessTraffic` logs we can see it by counting the `ConnectionId` values per `Token3PUniqueId`, as this query shows:

```kusto
NetworkAccessTraffic
| where TimeGenerated > ago(1d)
| where TrafficType == "private"
| where UserPrincipalName =~ "someone@contoso.com"
| summarize Connections = dcount(ConnectionId),
            FirstSeen   = min(ConnectionCreatedTime),
            LastSeen    = max(TimeGenerated)
    by Token3PUniqueId, Token3PIssuedAt, Token3PExpiry
| order by Token3PIssuedAt asc
```

| ![Result of Query 4: tokens in the traffic log and the connections they carried](/post/2026/Sign-in-Frequency-and-CAE-on-Private-Access/images/query-4-result.png) |
|:--:|
| *Query 4: the tokens of one user, and the connections they carried.* |

In the `NetworkAccessTraffic` logs I first searched the Entra token id in the `UniqueTokenId` field — the description in the docs looks like it should be the one — and only a full text search in `EntraIdSignInEvents` brought me to the `Token3PUniqueId` field. On the Private Access rows I looked at, `UniqueTokenId` is empty. A nice additional find is that in addition to the token id there are also the `Token3PIssuedAt` and `Token3PExpiry` fields, allowing us to calculate the token lifetimes — I get up to almost 95 minutes, which is above the documented 60 to 90 minutes. My suspicion is that `Token3PIssuedAt` is not the issue time at all, but the token's not-before.

We can see an indication for that if we join the traffic log with the sign-in log over `Token3PUniqueId`:

```kusto
NetworkAccessTraffic
| where TimeGenerated > ago(1d)
| where TrafficType == "private"
| where UserPrincipalName =~ "someone@contoso.com"
| summarize Connections = dcount(ConnectionId),
            FirstSeen   = min(ConnectionCreatedTime),
            LastSeen    = max(TimeGenerated)
    by Token3PUniqueId, Token3PIssuedAt, Token3PExpiry
| join kind=inner EntraIdSignInEvents on $left.Token3PUniqueId == $right.UniqueTokenId
| order by Token3PIssuedAt asc
```

| ![Result of Query 5: the traffic log joined with the sign-in that issued the token](/post/2026/Sign-in-Frequency-and-CAE-on-Private-Access/images/query-5-result.png) |
|:--:|
| *Query 5: the traffic log joined with the sign-in that issued the token.* |

In my lab the matched sign-ins were exactly five minutes after `Token3PIssuedAt`. To be honest, I only noticed that because the timestamps did not match while I was searching for the right token id. Subtract those five minutes and the token lifetime lands exactly in the expected 60 to 90 minutes.

**Auditing client versions before you enable anything.** The configuration guide tells you to use the Global Secure Access traffic logs to validate which client versions your users are running. The quickest way there is the **Clients Activity and Status** [workbook](https://learn.microsoft.com/entra/global-secure-access/how-to-use-workbooks) under **Global Secure Access > Monitor > Workbooks**, whose *Active Clients* tab lists every client with its **Agent Version**. That is a good first overview, but for a rollout I want the counts rather than the rows:

```kusto
NetworkAccessTraffic
| where TimeGenerated > ago(7d)
| where DeviceCategory == "Client"
| summarize Devices = dcount(DeviceId), Users = dcount(UserPrincipalName), LastSeen = max(TimeGenerated)
    by AgentVersion, DeviceOperatingSystem
| order by AgentVersion asc
```

| ![Result of Query 6: client versions per operating system](/post/2026/Sign-in-Frequency-and-CAE-on-Private-Access/images/query-6-result.png) |
|:--:|
| *Query 6: client versions per operating system, counted.* |

`AgentVersion` is [documented](https://learn.microsoft.com/azure/azure-monitor/reference/tables/networkaccesstraffic) only as "the version of the agent connecting", among fields that otherwise deal with AI agents — it is the client version, and it matched my installed build. Since this only shows the clients that are connecting, the software inventory of Defender for Endpoint is a good second source, with two caveats: it only covers devices that deliver Defender Vulnerability Management data, and the client has to be picked up by the product catalog. In my lab it showed up on one of three onboarded devices, while on another one the client was running and simply missing from the inventory. So I would use it as a cross-check rather than as a complete picture:

```kusto
DeviceTvmSoftwareInventory
| where SoftwareName has "secure_access"
| summarize Devices = dcount(DeviceId) by SoftwareVendor, SoftwareName, SoftwareVersion
| order by SoftwareVersion asc
```

*Query 7: client versions from the software inventory of Defender for Endpoint.*

## The device signal in Universal CAE

Universal CAE lets us use CAE for all resources that are accessed through Global Secure Access. The application itself does not have to be CAE-capable, and this is one of the biggest strengths of Global Secure Access, because in Private Access scenarios we often find applications that will probably never implement OIDC, such as a file share or an RDP connection. How that works I described in [Token Replay Protection and the Compliant Network Check](https://chris-brumm.com/2026/04/Token-Replay-Protection-and-the-Compliant-Network-Check/).

What is new — and only for Universal CAE, which means for Global Secure Access — is the support for device signals in addition to the user signals. That extends the device state check Conditional Access already does at token issuance: a change of the device's state can now cut existing connections.

For a solution like GSA this is far more powerful than it looks at first, because the risk for access through GSA comes from compromised devices much more than from compromised users, and it therefore pays straight into the assume breach principle of a ZTNA solution.

To understand the reaction to a compromised device it is important to understand how the components work together. Defender for Endpoint reports its machine risk to Intune, where the device has to be covered by a compliance policy that uses it. From there it becomes a CAE trigger. And it stays one: as long as the alert in Defender for Endpoint is not resolved, the device stays non-compliant, so no new connection is possible either. When the alerts are resolved, by Defender for Endpoint itself or by a SOC analyst, the machine risk drops, the device becomes compliant again, and Global Secure Access allows connections.

| ![Picture 4: the MDE to Intune to Entra chain, and where it takes effect](/post/2026/Sign-in-Frequency-and-CAE-on-Private-Access/images/device-signal-mde-chain.svg) |
|:--:|
| *Picture 4: the MDE to Intune to Entra chain, and where it takes effect.* |

Let's have a look at how this looks in a demo. To trigger the whole chain I prepared a "ClickFix-like" near-real-time custom detection in Defender XDR. The PowerShell command it looks for is harmless and the detection is there for demo purposes only.

This part is essential and easy to miss: the device signal only has an effect if a Conditional Access policy requires a compliant device for the private applications. Without such a policy the client re-authenticates silently, and there is no mechanism to act on the event — the same is true for the user risk signal. The signals that invalidate a session by themselves, such as a disabled account, a password reset or revoked refresh tokens, need no special configuration, as long as CAE is not disabled in your tenant.

{{< video "https://github.com/crmhh/crmhh.github.io/raw/refs/heads/main/content/post/2026/Sign-in-Frequency-and-CAE-on-Private-Access/videos/CAE-DeviceRisk.mp4" >}}

> 💡 One thing was not really clear to me from its first introduction, and I stumbled over it again while examining this new feature: which time and how many prompts can I expect, and why does it vary?
>
> After some more tests I came to the conclusion that the grace period is per tunnel. In my lab I saw on a client with connected Private Access and Microsoft 365 profiles three prompts, at 1:18, 3:13 and 5:17 after the trigger, so the disconnect takes longer the more traffic forwarding profiles you run. I can't tell which prompt belongs to which tunnel.
>
> Fortunately this is now confirmed in the documentation as well: the known-limitations article was changed and states that the client prompts the user separately for each enabled tunnel, with a two-minute grace period each.

## Summary

| ![Picture 5: sign-in frequency and CAE side by side](/post/2026/Sign-in-Frequency-and-CAE-on-Private-Access/images/sif-cae-combined.svg) |
|:--:|
| *Picture 5: summary overview of sign-in frequency and CAE.* |

I started this post with the idea that the two features complement each other very well, that they pay into the Zero Trust principles of verify explicitly (sign-in frequency) and assume breach (CAE), and that they add to the least privilege part that application segmentation already covers well. Through the tests and the write-up that assumption was clearly confirmed for me, and the distance to classic VPN concentrators and to other ZTNA solutions that are not identity-aware keeps growing.

The most important message of this blog post is therefore that neither of the two features replaces the other or replaces application segmentation. Sign-in frequency, for example, gets stronger the more segmented my environment is.

My recommendation for the two features is different, though:

- CAE costs you nothing, and you want it for all of your use cases. For the device signals make sure that your Private Access applications are covered by a Conditional Access policy requiring a compliant device, otherwise the signal has no effect.
- Sign-in every time you should only use where it is appropriate, and never on Quick Access, because the user experience drops noticeably — around half a minute per prompt, and Windows only — and because the fail-closed behaviour carries a risk of its own.

There is also a security argument against showing users frequent prompts. If a prompt appears with every connection, all systems look the same to the user, and the prompt becomes just another element that can be easily clicked away. When used sparingly, it retains its significance: no prompt for the line-of-business application that someone uses all day, but a prompt when they open the financial system. The user maintains the connection between their own action and the required authentication, and it is precisely this connection that ensures an unexpected prompt stands out.

Global Secure Access keeps moving, and it gets better over time. Both of these features depend on a minimum client version, which makes keeping the clients current more important than it used to be. That got easier in November: the Windows client now [updates through Windows Update](https://learn.microsoft.com/entra/global-secure-access/reference-windows-client-release-history).

## Attribution and References

Thanks to [Alexander Pavlovsky](https://www.linkedin.com/in/alexpav/) for input, discussion and proofreading — and to [Fabian Bader](https://cloudbrothers.info/) for showing me how to use a full text search properly.

- [Microsoft Learn: Microsoft Entra Private Access sign-in every time (preview)](https://learn.microsoft.com/entra/global-secure-access/concept-private-access-sign-in-every-time)
- [Microsoft Learn: Configure sign-in every time for Microsoft Entra Private Access (preview)](https://learn.microsoft.com/entra/global-secure-access/how-to-configure-sign-in-every-time)
- [Microsoft Learn: Conditional Access adaptive session lifetime policies](https://learn.microsoft.com/entra/identity/conditional-access/concept-session-lifetime) — where **Every time strict (preview)** is specified
- [Microsoft Learn: Universal Continuous Access Evaluation](https://learn.microsoft.com/entra/global-secure-access/concept-universal-continuous-access-evaluation)
- [Microsoft Learn: Known limitations for Global Secure Access](https://learn.microsoft.com/entra/global-secure-access/reference-current-known-limitations)
- [Microsoft Learn: Conditional Access device platform conditions](https://learn.microsoft.com/entra/identity/conditional-access/concept-conditional-access-conditions#device-platforms)
- [Microsoft Learn: Global Secure Access workbooks](https://learn.microsoft.com/entra/global-secure-access/how-to-use-workbooks) — where the **Clients Activity and Status** workbook lives
- [Microsoft Learn: Global Secure Access client for Windows release notes](https://learn.microsoft.com/entra/global-secure-access/reference-windows-client-release-history) — client versions, and the Windows Update rollout
- [Microsoft Learn: NetworkAccessTraffic table reference](https://learn.microsoft.com/azure/azure-monitor/reference/tables/networkaccesstraffic) — the traffic-log columns used in the queries above
- [Microsoft Learn: Microsoft Entra authentication and authorization error codes](https://learn.microsoft.com/entra/identity-platform/reference-error-codes) — the canonical AADSTS list, and the [error lookup service](https://login.microsoftonline.com/error?code=70046) it points to
- [Fabian Bader: Other Entra ID / Azure AD SignIn errors](https://cloudbrothers.info/en/entra-id-azure-ad-signin-errors/) and [f-bader/EntraID-ErrorCodes](https://github.com/f-bader/EntraID-ErrorCodes)
- [Chris Brumm: When DNS Lookups Trigger MFA (2026)](https://chris-brumm.com/2026/07/When-DNS-Lookups-Trigger-MFA/)
- [Chris Brumm: Private DNS Suffix and Segment Hygiene (2026)](https://chris-brumm.com/2026/08/Private-DNS-Suffix-and-Segment-Hygiene/)
- [Chris Brumm: Token Replay Protection and the Compliant Network Check (2026)](https://chris-brumm.com/2026/04/Token-Replay-Protection-and-the-Compliant-Network-Check/)
- [Chris Brumm: Global Secure Access in Conditional Access (2024)](https://chris-brumm.com/2024/08/06/Global-Secure-Access-in-Conditional-Access/)
