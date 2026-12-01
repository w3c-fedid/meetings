# FedID WG/CG Telecon, 2026-12-01

* Moderators:  Heather Flanagan

* Scribe: Evan Prodromou

* Call-in details: see [https\://www\.w3.org/groups/wg/fedid/calendar/](https://www.w3.org/groups/wg/fedid/calendar/) 

* Charter: [https\://www\.w3.org/2025/02/wg-fedid.html](https://www.w3.org/2025/02/wg-fedid.html) 

# Agenda

## Logistics

## The FedID WG call will be held at 15:00 UTC.

* ## We are using Zoom for the meeting.

  * ## Please log in to see the [W3C FedID WG Events Calendar](https://www.w3.org/groups/wg/fedid/calendar/) for dial-in details.

  * ## Participation is restricted to [FedID WG participants](https://www.w3.org/groups/wg/fedid/participants/) and [FedID CG participants](https://www.w3.org/groups/cg/fed-id/participants/).

  * Zoom AI enabled for transcription.

## Agenda

* Administrivia  
  * Scribe volunteer(s)?  
  * Reminders:  
    * [Working Group Membership](https://www.w3.org/groups/wg/fedid/), [Community Group Membership](https://www.w3.org/community/fed-id/)  
    * [W3C Code of Conduct](https://www.w3.org/policies/code-of-conduct/)  
    * [FedID CG/WG process](https://github.com/w3c-fedid/Administration/blob/main/proposals-CG-WG.md)  
* Ecosystem Updates (10 minutes)  
* Discussion (40 minutes)  
  * [Add optional icons field to IdentityProviderClientMetadata \- \#849](https://github.com/w3c-fedid/FedCM/pull/849)  
  * [Add optional branding field to IdentityProviderWellKnown \- \#863](https://github.com/w3c-fedid/FedCM/pull/863)  
  * [Delegation API](https://w3c-fedid.github.io/delegation/)  
  * [\<login\> element](https://github.com/fedidcg/login-element)  
* Any Other Business (AOB)

# Notes

## Admin

- No additional credentials API discussion today  
- [Working Group Membership](https://www.w3.org/groups/wg/fedid/), [Community Group Membership](https://www.w3.org/community/fed-id/)  
- [W3C Code of Conduct](https://www.w3.org/policies/code-of-conduct/)  
- [FedID CG/WG process](https://github.com/w3c-fedid/Administration/blob/main/proposals-CG-WG.md)

### Ecosystem Updates (10 minutes)

* Notable: call for contract to finish the IdP  
* Igalia to start contract 1 Jan 2027 \- Jul 2027  
* Dev trial for idp registration API, will implement ActivityPub/ATProto/LinkedWebStorage  
* Can log in with handles  
* ATProto prototype behind a flag  
* “Dev trials” \- evidence of product market fit  
* Technology must show an intention to change, by users and implementers  
* Does not require prod checks  
* Next step is productization \- Chrome stable without flags  
* Compelling market and compelling productionization  
* RPs have more incentive if more accounts are available on IdP

## Discussion

* [Add optional icons field to IdentityProviderClientMetadata \- \#849](https://github.com/w3c-fedid/FedCM/pull/849)  
* [Add optional branding field to IdentityProviderWellKnown \- \#863](https://github.com/w3c-fedid/FedCM/pull/863)  
  * SG: These are things that have been implemented but not documented  
  * SG: \#849 Allows IdP to provide iconography, uncredentialed requests to get metadata about RPs, esp. TOS and privacy policies, include logos  
  * SG: These are manually checked for e.g. spoofing  
  * SG: \#863 is useful for email verification; same infrastructure as for FedCM  
  * SG: no config URL available, so branding info is put into the well-known file  
  * SG: to come: IdP registration API for registering a logo for network  
  * SG: RP wants to give branding information for itself (logos, names, …), not yet spec’d out  
  * Evan: These seem like common sense, but there also seems to be complexity around branding and potential spoofing. Are there other things we should be looking out for with these two PRs?  
  * SG: Browsers only show in the UI the origins. Origins are difficult for users to parse. Spoofing possible with images and names; as with origins\!  
  * SG: Other issues: fallbacks and timeouts to prevent an IdP from stalling the multi-idp interface  
  * HF: Need reviewers?  
  * SG: Brandon or Christian to review  
  * Tim (from chat) \- There is probably some overlap with Verifier ID here, especially the plan for it to live at the top of CredMan.  
  * Tim: Should find synergy or hold the PR until Verifier is done  
  * SG: aware of the work, does reconcile, not mutually exclusive, some work to merge different CredMan APIs  
  * SG: some have different names for the same term, need to have more cohesion between credential types  
  * SG: logos need attribution so that users know what data is coming from where  
  * Tim: All information in FedCM is self-asserted, may conflict with strongly asserted information at CredMan layers  
  * SG: Might be conflict, might be a choice, might have different trust levels  
  * Ted: red and green are bad things to use for guidance to users\! Colourblindness makes these hard to use  
  * HF: I’m giving SG homework to read up on Verifier ID and CredMan API, and do please update the PRs to make sure that Christian and Brandon have a chance to review  
* TPAC side conversation HF \+ browsers  
  * HF: meeting to discuss how to work with other browser vendors to get them to participate  
  * HF: meeting notes are in the repo  
  * HF: checked with Apple and Mozilla  
  * HF: requested smaller more focused core for FediCM, which was a previous concern for Google  
  * HF: Also privacy properties, including preventing IdP from knowing which RP the user visits  
  * HF: How much browser control over user experience, intrusive signup prompts  
  * HF: Additional modes and mechanisms may be hard to implement in Firefox  
  * HF: Also, how to decentralise? May be some systemic bias towards large IdPs, has been somewhat fixed  
  * HF: relationship between fedcm and passkeys  
  * HF: getting to core, with privacy: can be handled with delegation and \<login\>  
* [Delegation API](https://w3c-fedid.github.io/delegation/)  
  * HF: this is draft text developed by SG in October  
  * HF: background is TPAC side conversation (see above)  
  * SG: Overloaded term\! Means different things for different people  
  * SG: 3 formats originally: permission-oriented, mediation, delegation  
  * SG: permission-oriented is (I missed this)  
  * SG: mediation is what we have right now  
  * SG: delegation not backwards compatibility for RPs  
  * SG: Hard to address at scale while retaining federation  
  * SG: ATProto, LWS, ActivityPub can all get started with this  
  * SG: Email Verification Protocol; providers don’t know about websites  
  * SG: We know this change required RP changes, but that was OK  
  * SG: Issuer gives token to browser passed to Web site  
  * SG: Aaron, Bumblefudge and SG worked on handle verification, works like Email Verification  
  * SG: Registration API is decentralised, not concentrated in enumerated IdPs  
  * SG: Delegation is production-grade, will go out further  
  * SG: Backwards incompatibility; other browsers seem more open to redeploy RPs; are we open to BI changes?  
  * HF: There are 10 notes in the delegation document, not GH issues. Should we move to GH?  
  * SG: Outdated; should be merged to registration repo? Can we think of these as independent, or should they be a single package?  
  * HF: For the group to be helpful, let’s make sure we have up-to-date information to review  
  * SG: Merge repos for registration and delegation?  
  * HF: objections? \<none\> Let’s make this the next correct step.  
  * SG: Better name for decentralised FedCM, IdP Registration  
  * Bumblefudge: “Open World” is good  
  * Tim: “Link-my-IdP API”

## AOB

# Queue 

*  \<please use Zoom hand-raise\>

# Attendees (sign yourself in)

* Heather Flanagan (co-chair)  
* George Fletcher (independent)  
* Theo \- Thick ( solid-cg )   
* Aaron Coburn (Inrupt)  
* Sam Goto (Google Chrome)  
* Yi Gu (Google Chrome)  
* Evan Prodromou (Social Web Foundation)  
* Abhishek Madan(Google Chrome)  
* [bumblefudge.com](http://bumblefudge.com)  
* [Ted Thibodeau Jr](https://github.com/TallTed/) (he/ him) ([OpenLink Software](https://openlinksw.com/))  
* Isaiah Inuwa (Bitwarden)  
* Wendy Seltzer (co-chair)  
* Ryan Qin (Google Chrome)

# Regrets

* Christian Biesinger


