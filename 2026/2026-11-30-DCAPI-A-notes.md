# FedID WG Telecon — DC API Series A, 2026-11-30

* Moderators: Heather

* Scribe: Matt

Call-in details: see [https\://www\.w3.org/groups/wg/fedid/calendar/](https://www.w3.org/groups/wg/fedid/calendar/) 

Charter: [https\://www\.w3.org/2025/02/wg-fedid.html](https://www.w3.org/2025/02/wg-fedid.html) 

# Agenda

* Administrivia  
  * Scribe volunteer(s)? [Matthew Miller](mailto:matthew.miller@onespan.com)  
  * Reminders:  
    * [Working Group Membership](https://www.w3.org/groups/wg/fedid/)  
* Ecosystem Updates (10 minutes)  
* Issues & PRs  
  * [Add privacy considerations on centralization of trust and user choice \- \#598](https://github.com/w3c-fedid/digital-credentials/pull/598)  
  * [Privacy Considerations: state the user agent's baseline linkability assumption \- \#528](https://github.com/w3c-fedid/digital-credentials/pull/528)  
* Any Other Business (AOB)

# Notes

## Administrivia

* Heather: Welcome

## Ecosystem Updates

* Lee: Japan launched their national government ID, MyNumber card, with DC API support just before Thanksgiving. Japanese RPs can now request presentations, though not sure if it’s mandated like in the EU.

## DC API Issues & PRs (45 minutes)

### [Add privacy considerations on centralization of trust and user choice \- \#598](https://github.com/w3c-fedid/digital-credentials/pull/598)

* Tara: Concerns around misuse of this functionality, such that there’s be overrequesting of info when it’s not needed. Text has been added about this as this PR. Nick had a question about centralization. The proposed UI was added with uncertainty about where else to mitigate this issue.  
* Heather: Is this   
* Tara: I thought this was more contractual than technical.  
* Lee: There are things we’re trying to do in the ecosystem to mitigate this. The issuer can determine which wallet the credential ends up in. The verifier doesn’t get to know the identity of the wallet. The centralization aspect is, can users put their credential into whatever wallet? The answer is no, and this No is baked into various regulations around the world. We can certify wallets do XYZ, then issuers can allowlist wallets. But there are also issuers that will only ever issue into their wallet and that’s how it will only ever be.  
* Christian: There are things we can do policy wise, but these will take time.  
* Nick: This PR was proposed to close two issues Kyle from Brave raised (291 and 293), as well as one I’ve raised. I think this is about verifiers consolidating choices around issuers, e.g. verifiers only accept a specific issuer or drivers license. If we can’t come up with anything to protect against this, yes, that would be disappointing and would continue to be reasons that were formally raised against the API. We should say so in a PR if that’s the case. This PR is saying we can do something about this.  
* Lee: There’s three issues muddled in here. User choice, where they can store their credentials and we can’t probably do much about; over-asking, which is a separate problem; and verifier acceptance, which they accept and can create barriers on the internet. They’re probably separated out in the issues. The PR only really addresses the problem of users having N suitable credentials and being able to select one of them.  
* Heather: So there are some proposed changes to the text.   
* Tara: I agree that this is conflating similar issues. I’ll work on updating the PR.  
* Nick (chat): I think Martin elaborated on the centralization risk of verifiers choosing issuers: [https\://github.com/w3c-fedid/digital-credentials/issues/298](https://github.com/w3c-fedid/digital-credentials/issues/298)   
  * Nick (chat): the WG closed that one because we mentioned the risk and Martin didn't reply  
* Heather: Any other questions on this one?  
* Nick: On 298 I suggested we could do some mitigations. Question for the group: are we trying to mitigate, or simply be honest?  
* Heather: Chair hat off, I think actually having mitigations where possible makes a lot of sense. There’s a variety of types of credentials that will go through the DC API. Trying to apply the same mitigations to all of them might not make any sense. We can’t assume mitigations for low-assurance credentials will be applicable to   
* Matt: For where we are in the group, could we identify privacy risks more quickly than we can provide mitigations? Identify the problems in the spec, continue to explore them. Where is the urgency? In the name of unblocking getting to CR, should we get the issues captured in the spec for Level 1, commit to getting what we can, later. Trying to draw a line of which things we try to mitigate, have that conversation after CR, but before CR try to identify the set of issues. This admits that DC API exists in the wild, is already being used; putting mitigations and identifications in CR is not going to change that fact.   
* Nick: I agree it’s being used in the wild. I’ve been saying we should have tried to do mitigations earlier. I queued to say we should talk about mitigations, even as we also describe the threats. E.g. lists as ways to avoid the accidental harm of wallet exclusion. Instead of mandating one wallet, mandate use of a list that can be expanded. Accountability, if you’re trying to get proof of human being, legal name, you wouldn’t normally ask for their drivers’ license; if we had some accountability of reasons/purposes for skiing, then some outside accountability, e.g. legal not technical, could hold the over-askers to account.   
* Wendy: I queued up in response to the question, “are we trying to mitigate or enumerate.” Chair hat semi-on, as a chair I think we’d be doing our work best if we made a spec that addresses the privacy considerations. At least the one within our remit. If listing them identifies things outside of our sphere, and by good architectural design are things we cannot address, then including places where those discussions and mitigations are more appropriately taking place can be good as well. Where we can do better for the world we should.  
* Christian: We can provide some guidance on how to deal with some of the issues. There are others, particularly regulatory, that we cannot solve. Including more in the spec can help inform those responsible parties.

### [Privacy Considerations: state the user agent's baseline linkability assumption \- \#528](https://github.com/w3c-fedid/digital-credentials/pull/528)

* Heather: This one’s already merged. Is there anything anyone wants to say about it still?  
* Nick: I think the PR misstates some things. The PR says permissions UI will mitigate linkability, which seems misleading because this approach wouldn’t. Yes, any presentation might be linkable, and the user agent and the user would not know, so the browser just tells that to the user. But we said we don’t want to end up with that. We should be clear about this in the spec if it’s a fundamental problem. I don’t think user agents could do anything about this even if we assumed no response encryption.  
* Matt: Linkability, if you present your mDL ID everywhere, that becomes a supercookie?  
* Nick: THat’s not especially the problem, so much as even if you just give your age, there might be a linkable signature or other protocol artifact. I don’t think we can prevent the linkability of presenting your full government ID, but rather if you just present your age, is that linkable still?  
* Mohamed: If you add more friction to presenting the full, reduce the frequency of those asks. Regarding the larger problem, do you have mitigations to suggest?  
* Nick: I had suggested coordination that on low-disclosure cases, we could build cross-layer coordination that enables guarantees to the user that it’s unlinkable presentation. Hence my recommendation that it’s not purely siloed by layer. Other times implementers have talked about high-friction requests.  
* Mohamed: We still have a notion of friction, different from interstitial. Regarding returning age, the browser can’t see into the response to know whether only age is being reported  
* Nick: I agree, under this design there’s not much that the browser can do.   
* Mohamed: So what you’re suggesting is we explicitly acknowledge this fact in the spec?  
* Nick: I’d prefer to design something that helps users understand what’s being requested.  
* Mohamed: If this API was built in such a way that we’re seeing increased utilization, then we will be in a better place to iterate on the design here.  
* Wendy: A question we should really be answering in the spec is, “how are we better than custom schemes?” Providing a streamlined way to request information previously requested via custom schemes is probably not enough. We owe our consuming public an explanation of what we’re using the rails to enforce for them. I think this issue still offers us an opportunity to explore how this API is a more privacy-preserving way.  
* Nick: The problem with custom schemes is, you’d have the opacity: click a button, and the user has no idea what’s being returned. Previously we’d said we could put restrictions on things that end up in the registry, filtering of requests, make assurances of unlinkability. If we’re also not doing that, then the other issue 279 is still open…if we don’t have any actual protections around linkability then we’re probably taking a position about 279 as well.  
* Matt: The question how we’re better than custom schemes, I’d say a big one is phishing protection, reducing the ways that privacy violations can occur. As a user, I would love to have more privacy protections in there. As a participant, recognizing where W3C specs can have influence, I’m more cautious. I think yes, we are better than custom schemes because of phishing protection; the other problems are bigger and probably can’t be solved at the DC API level.   
* Nick: Maybe we can update an [old document](https://github.com/w3c-fedid/digital-credentials/blob/main/custom-schemes.md)  talking about how DC API is better than custom schemes.   
* Matt: I’m saying the phishing protection helps to mitigate risks, improve accountability.   
* Heather: Given all the thoughts on this, should we reopen Issue 122 then? Perhaps it hasn’t been solved after all.   
* Nick: I think we should mitigate or identify, I’m not particularly opinionated about which issue we use to do that right now. \[Apologies for the remainder of the meeting\]  
* Heather: looking for volunteers to help update the custom-schemes document

## Any Other Business (AOB)

* Matt: Nick’s question bout the phishing site potential calling the DC API. Other than origin reporting, what have we talked about? Is there any way to prevent the phishing site from getting the presentation? Unlike passkeys, the document isn’t origin-scoped.   
* Mohamed: the browser can play a role, once we have DC API. If we spot an issue, we can intervene.   
* Matt: like browser phishing protections already, we can be reactive.   
* Christian: we bind expected origin into the request, so it can’t be MITM’d. Wallet can check that. Trust ecosystem, someone onboards verifiers,   
* Matt: Assuming request signing. And leveraging verifier signing, wallet validation.   
* Simone: I’m sending the email for the European Commission, you have just a few more hours to give you   
* Matt: What’s involved?  
* Simone; they sent us a doc, Mohamed drafted some updates to point them at more recent work, this is a dialogue  
* Christian: Put another way, this is something the commission is doing with other in-progress specs. They’ve done a gap analysis, and now want to talk with the WG about it.  
* Heather: One more series A call, 14 December. One more Series B, Dec. 9\. … then we have a year-end break. We’ll keep the W3C Calendar updated. Please subscribe.


# Queue 

*  \<please use Google Meet hand-raise\>

# Attendees (sign yourself in)

* Heather Flanagan (co-chair)  
* Wendy Seltzer (co-chair)  
* Christian Bormann (Common Codes)  
* Nick Doty (CDT)  
* Matthew Miller (OneSpan)  
* Tara Whalen (W3C)  
* Simone Onofri (W3C)  
* Ryan Watkins  
* Mohamed Amir Yosef (Google)  
* Lee Campbell (Google)  
* David Waite (Ping)  
* Rene Leveille (1Password)

Regrets

* Ted Th.