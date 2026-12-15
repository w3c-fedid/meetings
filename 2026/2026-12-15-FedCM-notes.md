# FedID WG/CG Telecon, 2026-12-15

* Moderators:  Heather Flanagan

* Scribe: [Granola.ai](http://Granola.ai), reviewed by Heather before publication

* Call-in details: see [https\://www\.w3.org/groups/wg/fedid/calendar/](https://www.w3.org/groups/wg/fedid/calendar/) 

* Charter: [https\://www\.w3.org/2025/02/wg-fedid.html](https://www.w3.org/2025/02/wg-fedid.html) 

# Agenda

* Administrivia  
  * Scribe volunteer(s)?  
  * Reminders:  
    * [Working Group Membership](https://www.w3.org/groups/wg/fedid/), [Community Group Membership](https://www.w3.org/community/fed-id/)  
    * [W3C Code of Conduct](https://www.w3.org/policies/code-of-conduct/)  
    * [FedID CG/WG process](https://github.com/w3c-fedid/Administration/blob/main/proposals-CG-WG.md)  
* Ecosystem Updates (10 minutes)  
* Discussion (40 minutes)  
  * [IdPs cannot provide privacy policy, terms of service, and account management links at sign-up \#866](https://github.com/w3c-fedid/FedCM/issues/866)  
  * [IdP-Initiated](https://github.com/w3c-fedid/FedCM/blob/main/explorations/drafts/interception.md) status  
    * [TAG Design Review](https://github.com/w3ctag/design-reviews/issues/1184) results  
  * [IdP-Registration](https://github.com/w3c-fedid/idp-registration) status  
* Any Other Business (AOB)

# Notes

## Admin

* Scribe: AI tool used with group consent; transcript to be published with notes  
* Reminders: W3C Code of Conduct; CG/WG proposals process based on TC 39  
* Topics: IDP privacy policy issue (Abhishek), IDP-initiated/interception TAG review, IDP registration status

### Ecosystem Updates (10 minutes)

* Sam: Android is working on an implementation. Aiming for 2027\. Happy to bring Helen or Lee here to tell us what's happening. Expect it to take 6 months to a year. This is similar to what they reported at TPAC 2026\. Would roughly double FedCM’s deployment footprint (more native Android apps than web apps)

## Discussion

### [IdPs cannot provide privacy policy, terms of service, and account management links at sign-up \#866](https://github.com/w3c-fedid/FedCM/issues/866)

* Abhishek’s proposal: add optional privacy policy, terms of service, and account management URL fields for IDPs  
  * Currently only RPs can provide these; IDPs want them for legal reasons  
  * Three optional fields, backwards compatible  
* From Phil: research and education IDPs do provide privacy statement URLs; positive precedent  
* From Emelia: raised whether FedCM.json and the well-known web identity file should be merged  
  * Discussion at TPAC suggested merging, but no action taken  
  * [https\://drafts.thisismissem.social/draft-emelia-oauth-user-authorization-mgmt-uri/draft-emelia-oauth-user-authorization-mgmt-uri.html](https://drafts.thisismissem.social/draft-emelia-oauth-user-authorization-mgmt-uri/draft-emelia-oauth-user-authorization-mgmt-uri.html)  
* From Sam: supports merging; well-known file as site-level config, with config URL as a specialization that can override fields  
  * Privacy policy and terms of service in well-known would apply across all config URLs; individual config URLs could override  
  * Only known deployment using multiple config URLs is Google’s; may be a contrived edge case  
* From Christian (cbiesinger, Igalia): current implementation already supports pointing config URL at the well-known file  
  * Hard privacy property: accounts endpoint and login URL must remain at site (eTLD+1) level, not origin level  
  * Subdomain-based attack vector explains why: RP could collude with IDP to encode RP identity in a subdomain, leaking user visit data before consent  
* Resolution: Sam, Christian, and Emelia to follow up offline and report back  
  * Open question: is there any deployment other than Google that requires multiple config URLs? (Tim noted other IDPs may plausibly need it too)

### [IdP-Initiated](https://github.com/w3c-fedid/FedCM/blob/main/explorations/drafts/interception.md) status and  [TAG Design Review](https://github.com/w3ctag/design-reviews/issues/1184) results

* TAG resolution: “proceed with caution, some concerns but not blocking”  
  * Note: this is a new label, created about 2 months ago; not the standard “satisfied” outcome  
  * TAG recognized the value of browser-mediated federated login at scale  
* Key feedback areas:  
  * Semantic properties of redirect URI (cross-site or not): still needs follow-up  
  * Bounce tracking: clarified this doesn’t solve bounce tracking, but preserves federation in the presence of bounce tracking mitigations  
  * Agentic login: TAG asked how this relates; answer is still early and poorly articulated  
  * Explainer and privacy/security questionnaire had gaps; Sam has since updated these  
* Current deployment: live in Chrome Stable via Origin Trials; powering Gemini in Chrome for website sign-in  
* From bumblefudge: question on agentic login configurability  
  * Is it only available to one agent and the browser’s credential store? Can it be wired into a password manager for multiple agents?  
  * Sam: it is a security guardrail for agents; main requirement is to enforce that agents can only use federated login for sign-in, not sign-up  
  * Prompt shown to user per presentation (not per site by default); user can allow for a specific site always  
  * Human-in-the-loop for every agentic sign-in; screen recording available in the TAG review  
* 2027 plans: roll out IDP-initiated flow for regular (non-agentic) users; migrate Google’s OAuth flows  
* Chair hat off: Sam invited to present to the Agentic Web Community Group  
  * CG proposed last week, now collecting members; incubator for the Agentic Web Working Group  
  * Agentic Web WG under AC review, expected to open around January 15th

### [IdP-Registration](https://github.com/w3c-fedid/idp-registration) status

* Sam took a pass at cleaning up the registration and delegation explainers and specs using AI  
  * Still early and algorithms are still rough, but cleaner than before  
  * Delegation and registration repos kept separate for now (conceptually independent: can have one without the other)  
  * Bluesky team has implemented the registration pass but not yet delegation  
* Sam to follow up with bumblefudge to confirm handle verification spec changes are still aligned  
* From Emelia: handle resolution is being shoehorned into IDP registration without a proper standards process  
  * Should be taken to IETF (not the @proto WG, which is focused on app protocol, not identity) or another appropriate body  
  * Handle resolution only triggers in the worst-case fallback: user has no registered IDP, is not on the RP’s suggested IDP list, and needs active-mode resolution  
* From bumblefudge: wrote handle resolution as internet drafts assuming non-normative, CG-level incubation  
  * DID methods have a loose concept of handles but no normative refs; DID PLC not in queue for W3C norm ref  
  * Suggests defining handle resolution non-normatively so it isn’t a black eye if Safari/Firefox never implement it  
* Resolution: defer handle resolution to the relying party for now; move it to a separate piece of work  
  * Fits the broader model of a core FedCM spec with optional extension guidance split out separately

## AOB

* Last call of 2026; next call scheduled for January 12th  
* Heather to update the W3C calendar and publish notes and transcript within the hour  
* Wendy (WG co-chair): thanked Heather and all active participants

# Queue 

*  \<please use Zoom hand-raise\>

# Attendees (sign yourself in)

* Heather Flanagan (co-chair)  
* Christian Biesinger (Igalia)  
* Abhishek Madan(Google Chrome)  
* Ryan Qin (Google Chrome)  
* Emelia Smith  
* Phil Smart (Shibboleth/Jisc)  
* Wendy Seltzer (co-chair)  
* Isaiah Inuwa (Bitwarden)  
* [Ted Thibodeau Jr](https://github.com/TallTed/) (he/ him) ([OpenLink Software](https://openlinksw.com/))  
* bumblefudge  
* Theo  
* Sami Tikkala (Visa)

# Regrets

* Evan Prodromou


# Transcript

Meeting Title: FedID CG/WG (2026)  
Date: Dec 15, 2026  
Meeting participants: Heather Flanagan, et. al.  
Transcribed with Granola: [https\://granola.ai/transcript](https://granola.ai/transcript)

Transcript:

**Heather Flanagan's mic:**  
All right, um, while we are sort of just chatting, do I have any volunteers for Scribe today? With the group's permission, given that it is a small group, I can use one of my tools to take notes for us. I will review them in advance and I can put the transcript at the bottom, and anytime you say don't, don't record this, I will edit it. Is, is that something? That you all would prefer, or does anyone object? I should say, does anyone object? Please feel free to object. Okay, I'm not hearing objections, so I will do that, but that doesn't get you out of having to actually record your name, and if you can't record your name, let me know and I will do it for you. Okay, let me put that in here. Okay. Cool, cool. So that will be our scribe for today. As usual, we have reminders if you're here. This is one of the joint sessions between the community group and the working group because we're talking about FedCM, and the more the merrier. We are agreeing to abide by the W3C's Code of Conduct. If you haven't read it because you're like, eh, code of conduct, read it anyway. It's good for you. It's good rules to live by, especially when participating in standards. And if you're curious how ideas come into FedCM, we have as an ongoing link in our scribing doc. The process that we follow based on TC 39 ideas are incubated, and once we're satisfied with them, then they move on to the working group to actually be included in the spec. Any questions on administrivia? Okay. Then we've got a handful of items on the agenda today. We have a issue opened by Abhishek, which we're going to get to. We're going to talk a little bit about the IDP-initiated efforts and the tag design review results that came from that. And then we're going to talk about IDP registration. Is there anything else folks would like to add to the agenda? Okay. Hearing nothing. Do we have any ecosystem updates? Has FedCM been seen in the wild recently and how is it doing? Quiet time for FITC. Yeah. Okay.

**Sam Goto:**  
Well, maybe just perhaps the

**Heather Flanagan's mic:**  
Sam?

**Sam Goto:**  
Not from an IDP perspective, but Android's starting to work on an implementation as they kind of like were going over at TPAC. A month and a half ago, I think. And so that's going forward 2027, we're aiming at having a prototype. I can maybe bring Helen or Lee here to walk us through what they have in mind. Yeah, that's starting to move forward. We're starting to figure out how to share the codebase.

**Sam Goto:**  
Um, So we don't know yet how to figure out how to not redo the implementation for the UIs. But yeah, if that works, then That would almost double the deployment size of HCM because there are way more native apps, Android native apps, than there are web apps. So that would double the number or even more than double perhaps. The deployment of the footprint of HCM. Um, so yeah, that's— it's perhaps early, perhaps. But yeah, because we expect to take a while. Somewhere between 6 months to a year to materialize. But once it goes out, it kind of like goes from 2x in a day. So I figured it would be worth keeping you all updated. Update. Not much different from what they already reported on TPAC architecturally.

**Heather Flanagan's mic:**  
Definitely. Thank you.

**Sam Goto:**  
So if you want to get a sense of what it looks like, the TPAC section has the technical details. Not much different from that, but we're starting to like get into the second or third layers of the details.

**Heather Flanagan's mic:**  
Okay. Cool. Thank you. All right. For folks who just joined, just so you know, we're using one of the AI tools to help take notes. I will be reviewing those and including the transcript at the bottom of the notes page when it's done. Unless someone has a burning urge to actually do the scribing, at which point, happy to let that happen. Okay, um, let's move on to our discussion topics. So Abhishek, you have— you submitted something about privacy policies. I've dropped a link into chat for those of you who are following along there. Can you tell us a little bit about what you're thinking?

**Abhishek Madan:**  
Yeah, so essentially we wanted to add a way for IT to as well provide their privacy policy, terms of service, because right now it's only the RPs. And so we had some feedback from certain IDPs that, oh, we want to provide our privacy policy as well for legal reasons, so we thought we would include that as well. So it's a way for them to provide a privacy policy, a terms of service, and a way to manage, like a link to manage their accounts, like whether the IDP is signed into. And these are just— we wanted to make it backwards compatible, so the thought process was just essentially just create 3 optional fields where people can fill in the IDP privacy policy and we can present it if they provide that.

**Heather Flanagan's mic:**  
Excellent. Looks like you've got a really good write-up on this one. In the issue. Um, opening the floor for questions.

**Phil Smart:**  
Uh, yeah, just for what it's worth, certainly in the research education community, then IDPs do provide privacy statement URLs, so that's a plus one for that. There was at some point a talk of mandating that, but obviously that needs a way to achieve that. So, um, yeah, seems to make sense to me at least.

**Sam Goto:**  
Do you also have terms of service URLs too, Phil? In research and education, or is it just privacy policies? Privacy statements, information URLs. I'd

**Heather Flanagan's mic:**  
Phil.

**Phil Smart:**  
have to go and check the others. I can do that now though. I was discussing this recently, so let me have a look.

**Sam Goto:**  
It's great that there are precedents. It's great. Yeah, but terms of service, we're also seeing IDPs and RPs want to have terms of services and privacy policies exposed in the UI. So yeah, it'd be good to Maybe if there were more URLs you were aware of, it would be great for us to get a head start, but yeah, it'd be good to have the precedence. Yep, cool. I'll take a look. Thanks.

**Heather Flanagan's mic:**  
Other comments? Is anyone concerned about this going forward?

**Emelia S.:**  
My main question on this would be more related to the FedCM.json file. And whether we're going to merge that with the well-known web identity file or not. Because there was discussion, I believe, at TPAC where we said that we should merge them, but then we didn't take action on it for various reasons, I think. Yeah, that's probably on me. I do believe

**Sam Goto:**  
that we should merge them. Sorry. I do believe that we should be— an IDP should be able to expose all the same information that they would in the well-known file. So yeah, I do believe that that would be a good design choice. I was thinking that we could make the— like in the specification, there's a dictionary called like identity provider well-known something, and then it could subclass from the config. dictionary so that it inherits all the fields. So that would be like one way to construct it. But yeah, so the answer is yes. And yes, I do believe that— Abhishek, remind me. I think that you put the TT and TOS in the well-known file. Yeah, it's in the well-known file. Okay. Okay, but yeah, but back to

**Sam Goto:**  
Emilia's point, it would be equally appropriate for them to have it in the config URL. Perhaps. If the well-known file already inherited from config URL, then we would just have to put it in one place. Emilia. I was thinking that there are cases where IDPs want to have different config URLs. So I do think that my intuition is that we should keep the config URL but make it So that if an IDP wants to ignore that config URLs exist, then it can. But for IDPs that do want to have different config URLs, they can also operate with different config URLs. I believe that the one use case for having config URLs was allowing IDPs to choose different ID assertion endpoints. Um, If I had to guess, I think also there's different branding choices that they can make by having the config URLs. So I do think that there are cases where they're valid, Emilia. But assuming that you don't mind keeping them, but also allowing the endpoints to be existing, merging them into the well-known file. Would that make sense to you? I think we should just merge them and do away with

**Emelia S.:**  
Oh, did you break up or did you

**Heather Flanagan's mic:**  
Oops, you hit your mute button.

**Emelia S.:**  
Did I? Sorry. Yeah, it is possible to Uh, parameterize the .well-known paths. Someone in the OAuth community hopefully told me about that rather recently, so it is possible to parameterize that. Where it says registrations may also contain additional— the syntax of additional path components, query strings, and/or fragment identifiers to be appended to well-known URI or protocol-specific details. Um, so it is possible for using the well-known registration to have different URLs for different purposes. So also you're thinking that the RP would pass a path, like a whole subdomain on a

**Sam Goto:**  
path so that it can parameterize? The well-known spec just says add the .well-known part to the end, as

**Emelia S.:**  
far as I know. Uh, well, no, let me. I mean, there are 2 roles that it plays perhaps, like the discovery of the endpoints, but the most important role it

**Sam Goto:**  
plays is that it has to be a single one per site. Because the accounts endpoint can't have any annotations in it. Yeah, and the well-known file, you can— if you wanted to have 2 different well-known files, you could do that. Yeah, so

**Emelia S.:**  
you imagine that it will have like 2 well-known files called the same, with the same name, but one at the site level and another at

**Sam Goto:**  
Not at the site level. Have a look at the— hang on. No, we cannot, we cannot do that.

**cbiesinger (he/they, Igalia):**  
We cannot do that. It breaks privacy properties that

**Sam Goto:**  
we need. The site level. Have a look at

**Emelia S.:**  
the... Hang on. No. We cannot we cannot do that. 

**cbiesinger (he/they, Igalia):**  
We cannot do that. It breaks privacy properties that we need. Oh,

**Sam Goto:**  
no. I think she... I think Amanda is suggesting that we that we have both. We have one in the site level, Christian, and that keeps the account's endpoint privacy properties.

**cbiesinger (he/they, Igalia):**  
I mean, that's effectively what we have today, except that we call it a configurer. If an IDP wants only one file, then they

**Sam Goto:**  
can just put all the information in the well-known

**cbiesinger (he/they, Igalia):**  
file and specify the well-known file as the config URL. I guess I'm not sure what problem Emilia is trying to solve here. I'm not sure what problem is trying to be solved by supporting multiple config URLs. The problem is that solved by that is that an IDP might want to allow

**Emelia S.:**  
different branding for different, you know, products, like they might have different icons for enterprises

**cbiesinger (he/they, Igalia):**  
as consumers or something like that, or The thing that's actually used in production right now by an IDP is that for complicated reasons, they have to have different ID assertion endpoints in different contexts. Yeah.

**Sam Goto:**  
That's correct. Yeah. That's that's that's maybe the point to

**cbiesinger (he/they, Igalia):**  
What I what I said in chat, which you probably didn't see, Sam, is if you Wouldn't that be changing how FedCM works with regards to security properties though? So the thing we care about

**Emelia S.:**  
with regards to privacy properties is that before. user

**cbiesinger (he/they, Igalia):**  
interaction. We cannot expose the RP and we cannot make We cannot have a grant request containing the RP. So because the ID assertion endpoint is after user interaction, that part is fine. It feels like we're having a lot of complexity here for a rather fringe edge case to me. I guess I don't see there's as much

**Emelia S.:**  
complexity really. Well, we've got 2 documents that contain basically the same data. It's

**cbiesinger (he/they, Igalia):**  
not the same data. We just said it was the same data.

**Emelia S.:**  
Like 5 minutes ago. Oh, well, I, I

**cbiesinger (he/they, Igalia):**  
It

**Emelia S.:**  
is, um, I do believe that it's— so I

**Sam Goto:**  
agree with Emilio that it's complex, that there are 2 files that has like— I think it would be fair to say that they have the same data to the extent that I do believe that it will be valid for IDPs to expose everything in the well-known file, have config URLs at all. I do think that that would be a valid deployment. I do believe that that would be a simpler deployment too.

**Heather Flanagan's mic:**  
He said that. Go ahead, Sam.

**Sam Goto:**  
Yeah, you can totally— I mean, you can do that today. You can put everything in the well-known file and specify the well-known file as your config URL. Oh, except that the spec doesn't allow it right now. Yes, it does. What do you mean it doesn't

**cbiesinger (he/they, Igalia):**  
allow it? Like, you can't have, um, you can't have— the well-known files dictionary doesn't

**Sam Goto:**  
inherit from config URL. Yeah,

**cbiesinger (he/they, Igalia):**  
but it's not a problem with additional fields. Like

**Sam Goto:**  
nothing enforces that you don't have additional fields. No, no, it doesn't. Yeah, but I'm saying like neither the spec nor the implementation is written that

**cbiesinger (he/they, Igalia):**  
way. Like it's not possible. Implementation supports it. Implementation doesn't care. No, no,

**Sam Goto:**  
so let's say an IDP wanted to expose itself without exposing a config URL. Oh, you're saying

**cbiesinger (he/they, Igalia):**  
that they could— the

**Sam Goto:**  
RP could just point to the config URL as if it was the well-known file, like point it to the well-known file? Yeah. Oh yeah, I think that would be fair. Yeah, but then yeah, maybe one argument to make is that maybe it would be

**cbiesinger (he/they, Igalia):**  
useful to have the RP not point

**Sam Goto:**  
to the actual config URL, but just the origin. I see the point you're trying to make, Christian. I see the point you're trying to make. Yeah, but maybe there's a cleaner way to do this and not have The RP have to specify a config URL, but just by knowing that the well-known exists at the site-level origin. But I see the point you're trying to make. It is the case that it's able to expose itself just with the well-known file, but I do agree with Emilia that Like at that point, the well-known file and the config URL are the same file. So, so maybe we shouldn't have like 2 names for the same thing. Would you agree with that? Yeah, I mean, so yeah, I mean, I kind of see where that's coming from, but I mean, we cannot avoid having the accounts endpoint and the login URL at the site level. Correct. Yeah, that's correct. Yeah, that I

**cbiesinger (he/they, Igalia):**  
agree with. I don't know if Emilia, you got that nuance, but yeah, that I think it's a hard privacy property that needs to be kept. So I don't really see the

**Sam Goto:**  
difference between these 2 files. Like, well, I mean, the one important privacy property is that one—

**Emelia S.:**  
hang on, if we say, if we say that the account URL and the login URL

**Sam Goto:**  
are at the origin level,

**Heather Flanagan's mic:**  
Hang on, Sam, let Emelia finish.

**Emelia S.:**  
Then maybe all these departments. Site level, then origin level. Is kind of effective because it's a well-known file. The data

**cbiesinger (he/they, Igalia):**  
within that file

**Emelia S.:**  
Currently it is the accounts endpoint and the login URL, but it can be some additional data as far as I recall. Such as the provider euros. Current— and the new proposal here in 867 proposes adding 3 new additional URLs in. And the question is, do those go in the config file or do they go in the well-known file? And I'm arguing that it would be simpler to have just one file here, full stop. It would be still in line with the security properties. It would change some of the deployment strategies that you might have. But I think in a case of an enterprise versus a regular user IDP, they would probably have different endpoints anyway. Oh, but you're not allowing different endpoints with what you're proposing. Why not? What do you mean? You said it had to be the same file. Yeah, but it's based on origin, so— No, no, no, no, no,

**cbiesinger (he/they, Igalia):**  
no. Like I said, it's based on site, not on origin.

**Emelia S.:**  
Wouldn't the well-known file

**cbiesinger (he/they, Igalia):**  
be looked up on auth. Some

**Emelia S.:**  
domain.example? No, it's looked up based

**cbiesinger (he/they, Igalia):**  
on the ETLD+1. So for example, looking at

**Emelia S.:**  
accounts.google.com/.well-known, we're looking at google.com/.well-known. Is that a

**cbiesinger (he/they, Igalia):**  
design choice that we have to stick by? Yes, because of the privacy properties, because otherwise it would be trivial to, to work around that by using subdomains.

**Emelia S.:**  
It's

**cbiesinger (he/they, Igalia):**  
actually a flaw that Ben found, uh, Pilla found. We initially had it as, as not a well-known file, Emilia, but then, um, so the way this can be attacked— it's written somewhere

**Sam Goto:**  
that we can point you to— but the way this can be attacked is the RP can collude with the IDP. And they can put the RP's name in the subdomain of the well-known file, so they could do like rp.com.idp.com. And then, um, and then they can annotate, and then that can generate like a new accounts endpoint with the RP's, uh, token in it such that when the browser makes the accounts fetch It sends the user's first-party cookies and the RP's name, which reveals to the IDP that the user's going— that's visiting an RP before any consent.

**Heather Flanagan's mic:**  
Okay.

**Sam Goto:**  
So it was an attack that was found, and the way that we found to constrain that attack is by forcing it to be at the site level. Okay. In which case, these properties shouldn't be in the well-known file, then they should be in the config URL, and we should be very explicit in what the well-known

**Emelia S.:**  
file is actually used for. Whoa. Well, so the way— what I was going to propose is I do believe that it is an exception. I do believe

**Sam Goto:**  
it's an exception to operate multiple config URLs. That is, I believe at this point it's only the Google server that has this requirement, which Some would say it might be contrived. So I do believe that it wouldn't be— that nobody else in practice but Google. So I do agree that it would be useful to have everything in the well-known file because every other IDP would be able to expose itself just with the well-known file. And so what I, what I was going to suggest is to have the well-known file inherit from the config URL dictionary so that it can have all these properties and so that an IDP can expose itself just with the well-known file. And then, but still maintain the config URL just for IDPs that want that level of flexibility. But just to treat that as an exception to the rule and maybe work towards deprecating that too, like if we can find a way with the Google Site Home Settings rule team. So I think to more directly answer the question, I think the reason why they wanted those URLs in the well-known file As a URL is so that email verification can access it, which

**cbiesinger (he/they, Igalia):**  
doesn't have config URLs. Although Sam can correct me if that's incorrect because I no longer have access to those internal conversations. Well, the— no, well, config URLs we introduced way early in the process, right? No, no, no, no. I mean, there was— Emilia was mentioning the current issue where we are adding URLs to the well-known file. That's what I was talking about.

**Sam Goto:**  
No, no, no, no, no. Oh, actually, no. Terms of service

**cbiesinger (he/they, Igalia):**  
and privacy policy is actually for— it's not for email verification. It's for actually— we're planning to use it for social login. If you only want it for FedCM, why do you want it in

**Sam Goto:**  
the well-known file? It doesn't have to be in a well-known file. It could equally— it could also be in the config URL, but the mental model that I have at least is that the

**cbiesinger (he/they, Igalia):**  
well-known file, it's kind of like a Like the config URL is a specialization of the

**Sam Goto:**  
well-known file, so it kind of overrides some, some of the attributes, but the well-known file allows you to declare like a site-level metadata about the IDP, and the config URL allows you to override like special case some of them so that you can expose yourself in a well-known file and have those attributes applied to every config URL. So that's my mental model at least, obviously with the exception of the accounts endpoint that the well-known file always overrides, but that's my mental model of well-known files and config URLs. Well-known is like a site-level config URL. And again, so if you have terms of service and privacy policies in the well-known file, it applies to every config URL. And if any config URL wanted to disagree with that specific choice, it could override it. That's why we started with the well-known file, because we figured that those are privacy policies and terms of service that apply across config URLs. Does that make sense? Yes. I mean, okay, I get where you're coming from, but that isn't really how this worked before. I don't think we have anything that works that way, that is specified in a version file but can be overridden in the config URL.

**Heather Flanagan's mic:**  
So I'm gonna jump in and suggest that what I'm hearing is that this needs to be better specified a little bit more clearly in the spec to understand.

**Sam Goto:**  
Yeah. We can follow up maybe, Christian and Emilia, and then we can work together perhaps to try to find some resolution. I agree that we can follow up, but yeah.

**Heather Flanagan's mic:**  
When and how and why to use the files and under what circumstances. And I do want to timebox this a little bit because we had a couple other things we wanted to talk about today.

**Sam Goto:**  
It does so. It does sound like that there's only one deployment where the config URL varies, and that is Google's deployment. Can we find at least one other organization that needs this property? Let's follow up offline perhaps. And then see where we can go.

**Heather Flanagan's mic:**  
Cool. And then bring it back, bring it back here.

**Emelia S.:**  
I believe that's true. Like, in practice, they are all using config URLs because that's how they're exposing themselves. But I think in practice, it's just a contrived Well, let's follow up. Yeah, so what I'm asking for is if there's another deployment other than Google using this contrived

**Sam Goto:**  
example that justifies having a config URL and a well-known file. Because if there's not, then maybe we should simplify it, even if that's not the easiest

**Emelia S.:**  
thing for Google. Should Okta ever do FedCM, we would need this. For who? Should Okta ever roll out FedCM for some use cases, we would probably need this.

**Tim Cappalli:**  
I think it's plausible, Emilia, that other IDPs will need it too.

**Heather Flanagan's mic:**  
Say again, Tim?

**Tim Cappalli:**  
So I don't think we necessarily need to deprecate it, but I agree that it's more complicated than it needs to be right now.

**Sam Goto:**  
Let's follow up because otherwise I don't think we're going to be able to cover the rest. And Emilia, maybe, yeah, let's follow up with Christian perhaps, and we can work together to report back to the group.

**Heather Flanagan's mic:**  
That would be fantastic. I think it would be very helpful for a good number of people. Okay, going to move on. Next thing I have on the list is the status of the IDP initiated, aka interception. That's the old name. This actually went in for a TAG review a while back, and Sam, I thought you might want to give an update on where we stand with IDP registration and what TAG said.

**Sam Goto:**  
It's good that we have a fellow TAG reviewer between us. Yeah, yeah, but were you part of the discussion and would you be able to give us a sense of what the room thought about the space?

**Heather Flanagan's mic:**  
I explicitly did not review this one because I wanted them to look at it.

**Sam Goto:**  
Okay. Well, I guess I can try to rephrase what I read in the GitHub issue. So if you could all please just share the GitHub link, you can read it for yourself. And Heather, you were closer than I was, so you probably— if you help, feel free to correct me where I'm wrong. I'll just give you my personal impressions of what I read. Like, the first 2 paragraphs, I think, set a lot of the tone, which I thought was very positive in that they understood, the tag understood like what the intent was at a deeper level. Because I think if you just look at it as a shallow level, you make some assumptions. But at a deeper level, I think they open Something along the lines of like, this seems like a wonderful step towards making the browser more involved in federated login, in mediating federated login. And at scale, right? And we understand the benefits of that. Why would the browser mediate federated login with regards to not just UX, but also the privacy properties that it can have?

**Heather Flanagan's mic:**  
No, because it wasn't discussed in the room really. It was mostly Hadley and I want to say Ehsan. So I might be able to give you some insight, but this is mostly from them.

**Sam Goto:**  
And so just the starting point, I think, was very— I took it as kind of like, oh, wonderful that I think they understand that. The intent at its core rather than just the mechanism. So I just wanted to pause here for a second because I think that gave me some— that gave us all kind of like a good intuition that we're going in the right direction in further and further mediating federated login. And this is compelling because it would do it at a scale, at an unprecedented scale, the specific proposal, the IDP-initiated request API. And so just wanted to pause there for a second because I thought that that was like, I could just stop there and then, and then just that's, that's the thing that I got out of that tech review. But I can go over the details, but like, I just thought that that was like the first kind of like a where there's a will, there's a way kind of like a proposition of like, oh, they seem to get the value proposition of that. Okay.

**Heather Flanagan's mic:**  
Kinda. I'm gonna say kinda. So the, They're definitely— they were definitely appreciative that you, you sent it in for review, but the, the thing to pay attention to is how they tag the resolution, which is, um, we've got some concerns but we're not blocking you, proceed with caution. So they recognized that, um, this had value, absolutely. Uh, and this could be dangerous.

**Heather Flanagan's mic:**  
But it's still early enough on that, that they're, you know, with the feedback they gave and given how you're thinking about it, they didn't see anything that they wanted to absolutely say, no, don't do it. But You're touching on some sensitive data and design patterns, and so they want you to just be careful.

**Sam Goto:**  
Yeah, yeah, yeah. No, I got that, but I feel like it's always— that seems like to be the common— like, I take that as the assumption of tech reviews is that Yeah, the proceed with caution is the overall guidance. I didn't get— if you— Yeah, yeah.

**Heather Flanagan's mic:**  
As you continue to go forward. Not actually. That's actually a very new tag, a very new label. Normally we would either say satisfied, no concerns, or We would push back with questions and then say pending external feedback or something like that. This, okay, we have concerns but we don't want to block you, is actually a very— that's new as of about 2 months ago because I created that label.

**Sam Goto:**  
Yeah, I just assumed that all of the satisfied labels always came with like, here are the things that you should be aware of. So there might be like a different classification. But yeah, so just digging deeper into the feedback, I think there was a lot of questions. There was one question that I think we still need to follow up on, which is the semantic properties of redirect URI. And that also is something that we need to figure out how to go about, if it can be cross-site or not, redirect URI. There were some questions that they had around In what way does this help with bounce tracking? And I had to clarify that it doesn't solve bounce tracking at all, but it allows federation to be preserved in the presence of bounce tracking mitigations. So it doesn't help bounce tracking or it doesn't. harm bounce tracking. It just makes it so that if you apply these mitigations that are planned, then it's the first construction that allows federation to be classified as a Valid cross-site exchange. They had questions about how What does this have anything to do with a Gentek login? And I think that would be a perfectly reasonable question to ask. And I tried to answer that question. It's a little confusing for us too. And so I don't think we have a clear answer to that question, but at least we gave you— we gave the tag a verbose answer to that question that is poorly framed and poorly articulated because it's so early but it is the case that to a large extent we designed and shipped and are exploring this API because we wanted to allow agents to log into websites with federated login. So I just wanted to make transparent that it does have an application that we— the thing that we want to get out of this is to enable, in addition to all the other benefits of UX and privacy, so it is also being used for agentic login. Um, What else? I'm trying to remember. What else was in there? Also, for what it's worth, they also noted a lot of like, um, I would call like, uh, Like there was a lot of things missing in the explainer and the privacy security questionnaire. There was a lot of things that were unclear in the explainer and the privacy security questionnaire that we needed to fill in. So there was a lot of structural tech writing kind of like put down on paper. And so I also took, for what it's worth, I took the AI on like writing down the answers and creating a private security questionnaire, also sending Mozilla and Safari standards positions. I did ping Joe Menander because I thought he would find it cute that it's something that does box tracking resilient. I didn't hear from him, but yeah. That's what I heard. Explain to us how bounce tracking works. How does this help? Explain how this applies to Assistant. Fix your explainers in your standards positions. Clean up the— clean up the— What you wrote, and I did act on all those things. And from a deployment perspective, this is in Chrome Stable, in Origin Trials, and it's what's powering Gemini in Chrome to log into websites. And yeah, that's it. Uh, hey. I had a question about this.

**Heather Flanagan's mic:**  
Fantastic.

**bumblefudge:**  
Uh, the Gentik login thing, I assume that's one of the triggers that they'd, uh, that, that, uh, people flagged as a, as a danger zone to proceed carefully around. Is, um, is that only available to one agent and the browser's credential store? Is there a way to wire that in?

**Heather Flanagan's mic:**  
Are there any questions for Sam?

**bumblefudge:**  
Like a password manager, multiple agents, how does that work? I didn't really understand it. Yeah, it's actually a secured guardrail for agents. Um, uh, it's the, the main requirement that we wanted to try to enforce. Was to make sure that agents aren't able to create accounts

**Sam Goto:**  
for websites, but use federated login just for sign-in, but not for sign-up. And and so it is a way to constrain the agent to so that the user— so that it by policy kind of we disallow agents to use federated sign-in for account creation, but just for sign-in. Just it happened like half of the sign-ins in Chrome are with social login. And so, and then, you know, 80% of the agentic use cases are behind a login wall. We wanted to allow agents to log into websites with your federated login credentials, obviously with user's consent, with user's permission. There's a human in the loop pass, and you can look at the UX, the demo. In the tag review, we recorded the screen. You can also try this in Chrome Stable with a Gemini account, I think. So it's available. In Chrome Stable, you can give this a try yourself. I think the circumstances, it might not be applicable everywhere, but yeah, I would tell you that the goal was to make it so that we put a guardrail in agents not to create accounts on websites just to help have them sign in. We don't necessarily need to It wasn't a guardrail that we thought that would always exist, but we figured that it would be a lot safer to only allow the agent to sign in as opposed to sign up. Does that answer your question, Bumblefudge? Well, I guess I was thinking more granularly, like, can you flag some credentials as, yeah, automatically use this anytime? Any site asks or Only do it for this allow list of sites or

**bumblefudge:**  
only do it for this subset of my credentials. You know what I mean? Like, I'm thinking more Of what? Like, if How configurable it is, because I hear auto. Sign in. And sign in versus sign up is the only axis along which I would want a policy, you know? Well, I mean, you should look at the screen recording. That should give you a sense. But we do prompt user. We do prompt the user. I think if you look at the screen recording, it might answer some of those questions. But we do prompt the user. We have a user-in-the-loop, human-in-the-loop

**Sam Goto:**  
prompt for every time the user wants to sign in to a website with their agent

**bumblefudge:**  
helping them. And so it's per presentation. It's not even

**Sam Goto:**  
per site. It's per presentation. There's an option that the user can say like allow for the site always or allow for other sites. I forget exactly what the— how the— but the default I think is per presentation. But I think that I do believe that there's a way in which the user can say like, you know, just allow this for every site or something. But I wouldn't— I don't know exactly the details. But yeah, there are— it's all within the user's control, I guess what I'm trying to say. Cool. And I should apologize, uh, you're— if you're driving, you probably didn't notice I was not here the first half of the meeting. I just joined, so apologies if you'd already gone over. No, glad to see you. Glad to

**bumblefudge:**  
see you. Yeah, we're hoping to have some

**Sam Goto:**  
time to go over the registration API too if you're

**bumblefudge:**  
around.

**Sam Goto:**  
Just for quick transparency, Heather, we did launch this largely for the Agentic login user experience. We didn't launch this for real users outside of when the agent isn't taking over their browser, and in 2020 is to start rolling this out for actual users too so that we can migrate Google's, you know, the IDP's OAuth flows in 2027, we expect that this will apply not only for agentic use but also for normal use.

**Heather Flanagan's mic:**  
That is in fact what's next. Do we have, before we get there, do we have any further questions on the IDP-initiated? Efforts?

**Sam Goto:**  
Yeah. Sure, sure. Yeah, happy to.

**Heather Flanagan's mic:**  
Chair hat off. Different chair hat on. This might be something I'll ask you to come present to the Agentic Web Community Group. Which is spinning up. Now, uh, it— I proposed it last week and it, it's, it's now collecting people and then it's the incubator for the Agentic Web Working Group, which is currently under AC review and expects to officially open around January 15th or so.

**Sam Goto:**  
Yeah, sounds wonderful. Yeah, cross-pollination for sure. Happy to come.

**Sam Goto:**  
So I took the last time that we met, it was noted rightfully so that a lot of the specs and the explainers were messy. And hard to follow. And I took the AI to make them less messy. And so I did take a big pass at, at, at a Cleaning up the registration spec explainer and the registration spec and explainer and the various resolution schemes. So I can't say that there are

**Heather Flanagan's mic:**  
Mm-hmm. Okay. Let's transition to IDP registration. What's going on there?

**Sam Goto:**  
Good yet, but they're at least cleaner than they were before, I believe, or at least that was the intent. It's a little confusing because it's a little early, but we did— I did try to clean them up. So if you look at both the registration explainer and the delegation explainer, it should hopefully read a little bit cleaner and how the specs kind of like relate to one another. Um, Um, There was suggestion, I think, that we were looking at. It was to merge the delegation and registration repo into a single one. I considered that. I didn't take that step quite yet. Um, but I'd be happy to if it's useful. I do believe that conceptually speaking, they're independent from one another, but I don't mind having them in a single repo if that's helpful. But right now I still kept them independent just because I As I was trying to think how they relate to one another, I did think that they are independent, meaning that you can have delegated things without registration, but you can also have registration without delegation. Prototyping experience, implementation experience perspective, for example, the Bluesky team has used, has implemented the registration pass but hasn't yet implemented the delegation pass just to show how You can use registration without delegation. This gets a little trickier when we allow you to type your own handles on your UI and we need resolution, but yeah, just wanted to report back to the group that from an implementation experience, the Bluesky team has put together a prototype and that I did take a pass at making the explainers and specs a little bit better. They're still a little confusing and the algorithms are still poorly written. We— I'm super glad to see that Christian is joining our calls. We did have Igalia bid on a grant to implement the registration spec, so we should see Christian Moore in this call, and I'll work with him more to take passes of implementation. And as the Bluesky team and as Christian is making implementation progress, I'm sure that the spec and the experience will change a bunch based on that experience. So yeah, expect more of this as we go along. Bumblefudge, I did update some of the handle verification specs. I'll follow up with you to make sure you still feel represented by it. It was mostly editorial, I think, but some of it I think it was mostly editorial, but yeah, I want to make sure that you're— we're still aligned. And so the next implementation pass at least will be with the Bluesky team to also implement delegation and then with Christian and Igalia to implement registration, and then, and I'll go from there. Does that make sense, Heather? Was that what you were looking for? Okay. No, not for me. Sorry, I, I've been slacking on GitHub notifications. I'll catch up before the next meeting.

**Heather Flanagan's mic:**  
Yep. Do we have any questions for Sam? Anyone else?

**Unknown speaker:**  
I think the main problem that I see in IDP registration at the moment is that we're trying to potentially implement a new handle resolution mechanism. Without going through a proper standards process for that.

**Heather Flanagan's mic:**  
All right, thank you, Sam. I'm really glad that, uh, the docs are getting cleaned up. I think that's, that's an important part to getting more people ready, willing, and able to engage with the work. Amelia.

**Emelia S.:**  
It's kind of shoehorned into the current IDP registration proposal, and I don't think it's necessarily a good idea to do it in that manner. And I think it would be better to take that to the IETF and have them formalise a handle resolution mechanism rather than end up with N+1 handle resolution mechanisms. Yeah, so I am working with the @proto community, Brian specifically, and Paul, on taking some of this to the IETF. I did meet with them in this last IETF, and I did attend the @proto

**Sam Goto:**  
IETF session. It's currently not in their charter to cover that specifically. I think they're still covering like some more basic things before we get to that. But they did, I believe that at least informally, Brian told me that We could have that in that working group. So yeah, so yeah, so we would No disagreement on my part. That would not be the right working group for it to be in. That working group is focused on app protocol. It is not focused on identity. Well, I was thinking that what I was, at least based on what I discussed with folks, was there's that work for IETF, and then

**Emelia S.:**  
there's also Link Web Storage and ActivityPub being

**Sam Goto:**  
done at the W3C, which we also met with

**Emelia S.:**  
folks like Evan and Bubble Fudge

**Sam Goto:**  
at TPAC, and Aaron. For those angles, and we would do that because those things are being done at the W3C, we will take it there too. Right, but handle resolution as a concept would need to be deferred. I'm saying it wouldn't be the ATP working group at IETF, but another working group at IETF would probably be the one that you would want to take it to. Yeah, sure. I shouldn't be putting it into the FedCM spec.

**Emelia S.:**  
As a, here's a brand new handle resolution mechanism, good luck. It should be something that's properly well thought out and actually takes in the needs of all of the stakeholders, because at the moment it doesn't.

**Sam Goto:**  
Crazy girl,

**Emelia S.:**  
what are you doing? Crazy girl. Possibly, yeah. I don't know about that. It

**bumblefudge:**  
overlaps because you have 2 handle resolution mechanisms that currently do use DIDs.

**Heather Flanagan's mic:**  
Okay, I'm gonna ask a stupid question. Chair hat off, because heavens befriend the chair, ask a stupid question. Would this be something that falls under, uh, the purview of, of DIDS?

**Sam Goto:**  
That I know of, which are DNS-based and HTTP-based, basically looks for a file to resolve that it is a— to resolve the link between a domain

**bumblefudge:**  
and a DID document. We thought

**Emelia S.:**  
you did that. We're sort of— we're mixing concerns. One is whether or not we need a norm ref, and the other is if we're checking with the right constituency DID methods. The DID method spec tells you how

**bumblefudge:**  
to define a DID method. Specific

**Emelia S.:**  
DID methods have the concept of a handle,

**bumblefudge:**  
but not really. Like specific DID methods which do not have norm refs None of them are currently norm refs, and DID PLC is not in the queue to become a norm ref at

**Speaker H:**  
W3C. So if you need a norm ref, DIDs won't

**bumblefudge:**  
help at all. This is not a DID. Concept. This is a very, very loosely defined Maybe it's your new thing? Concept in DIDs, but it is There is no constituency to ask for a specific— how a specific DID method implements a concept of a handle. And the DID

**Heather Flanagan's mic:**  
Okay.

**bumblefudge:**  
Right, so that's one thing. The other thing is like I wrote these as internet drafts. Because I did not assume we needed a norm ref. For this, I was assuming this was a Social Web Incubator community group issue, not an ActivityPub working group issue. If you need a norm ref, or you need the protocol itself or the identity system of activity. Pub, like the normative working group to. Weigh in on this, that adds a lot of time. I had actually assumed that this was an N+1 non-normative situation, non-normative spec community group incubation stage thing. If I think if you. Yeah, I'm sort of at a loss for how to do this on a more formal level. That I think is a different ask. And I'm not saying we should or shouldn't do either way. I'm saying I hadn't even thought about the more formal way of doing this. Yeah, I would say that the way forwards for now would be to defer handle resolution to the relying party, which is already what they do. And keep in mind that handle resolution is only for the worst of the worst case scenario, which is you do not have any IDP registered.

**Emelia S.:**  
You are not any of the recommended IDPs or the suggested IDPs from the relying party. And you need to resolve a handle to something that is actually your IDP. So it's like you've got to meet 3 conditions of not having been logged in on your IDP originally. For the FedCM registration to happen in order to then go to a site that uses FedCM, and you need to do a handle resolution at that point using the active mode. Flow. I.e., the blocking flow. Right. I would be inclined to say that we should not be defining handle resolution within IDP registration, kick that bucket down the road for a bit and let just the relying party do the handle resolution as they need to. Once the user hits submit on the input for the handle. I mean, I, uh, So okay, that helps. I was thinking of it as the triple fallback when none of the 3 happier paths have worked. I think You're, you're saying don't define it and kick

**bumblefudge:**  
the can. I'm saying define it non-normatively. So that the relying party has a suggestion that is not a CR, that is not a W3C says you're safe doing this. I think having a sort of non-normative or CG extension level thing. Allows some flexibility. It isn't a black eye for the spec if Safari and Firefox never implement this. Sort of triple fallback path. It's sort of a best effort thing anyways. So in that sense, I'm not sure we need the thoroughest global standards development org. Security review on the thing that we're specifying as an internet draft to give it— to be able to point towards like a way you could do it that we're not recommending in the recommendation. Yeah, which is why I'm saying that it shouldn't be in the current IDP registration proposal. And that it should be moved to a separate piece of work if we need it. And the simplest way of doing

**Speaker H:**  
that is to defer the handle resolution to

**bumblefudge:**  
the relying party for now.

**Heather Flanagan's mic:**  
So Well, that takes us to the top of the hour and splitting it out. Does seem to make some sense, uh, based on what I'm hearing. I'm also going to point out that this is, this is the kind of extension work that we talked about when we said you know, we want there to be a core FedCM, and then we want there to be, uh, you know, guidance for further on things you could do but you don't have to do. And rather than keep all of that in one big, you know, happy specification, we can split that out as needed. We wouldn't necessarily even have to point to it in the spec. We can talk about that later, but I think that's a That fits the model I had in mind for what we would be doing going forward anyway. With that, we are at the top of the hour and we are at the last call of the year. Our next call is currently going to be scheduled for January 12th. I'm going to be updating the W3C calendar today so that I can get everything actually Recorded and whatnot. I will be reviewing the meeting notes and transcript and getting those published in the next hour or so. Wendy, do you have any final words as the working group co-chair?

**Wendy Seltzer:**  
Thank you, Heather, for all you have done for the group and keeping us running smoothly. And thank Thanks to everyone who's been active in the group. I don't have anything to add at the moment.

**Heather Flanagan's mic:**  
Brilliant. Thank you all very much. Have a, uh, rest— resting break. And I will see you next year.

**Wendy Seltzer (she/her):**  
Cheers.

