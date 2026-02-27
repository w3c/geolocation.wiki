# [Self-Review Questionnaire: Security and Privacy](https://w3c.github.io/security-questionnaire/)

The full questionnaire is at https://w3c.github.io/security-questionnaire/.

For your convenience, a copy of the questionnaire's questions is included here in Markdown, so you can easily include your answers in an [explainer](https://w3ctag.github.io/explainer-explainer/).

---

This review is for the following spec: [Geolocation - W3C REC 20250818](https://www.w3.org/TR/2025/REC-geolocation-20250818/), additions and corrections since the dated last REC 2022/09/01 are [listed in the SoTD](https://www.w3.org/TR/2025/REC-geolocation-20250818/#sotd) of the spec.

01.  What information does this feature expose, and for what purposes?
Geolocation provides access to geographical location information associated with the hosting device. For more details, see [Section 1. Introduction](https://www.w3.org/TR/geolocation/#introduction).

Features in this version that may be of interest include:

- [Addition: support geolocation emulation](https://github.com/w3c/geolocation/commit/69cc724) ([#183](https://github.com/w3c/geolocation/pull/183))
- [Addition: Define units for accuracy](https://github.com/w3c/geolocation/commit/a30d713) ([#162](https://github.com/w3c/geolocation/pull/162))

02.  Do features in your specification expose the minimum amount of information
     necessary to implement the intended functionality?
This question is addressed in [Section 3.1. User Consent](https://www.w3.org/TR/geolocation/#user-consent).
The additions and corrections in this version do not affect this question.

03.  Do the features in your specification expose personal information,
     personally-identifiable information (PII), or information derived from
     either?
Yes.

04.  How do the features in your specification deal with sensitive information?
This question is addressed in [Section 3. Privacy](https://www.w3.org/TR/geolocation/#privacy).
The additions and corrections in this version do not affect this question.

05.  Does data exposed by your specification carry related but distinct
     information that may not be obvious to users?
This question is addressed in [Section 3.1. User Consent](https://www.w3.org/TR/geolocation/#user-consent).
The additions and corrections in this version do not affect this question.

06.  Do the features in your specification introduce state
     that persists across browsing sessions?
User Agents may persist the permission state described in [Section 3.4. Checking permission to use the API](https://www.w3.org/TR/geolocation/#check-permission) between browsing sessions. Refer to the "Privacy" section of the "Permissions" specification for more details.

07.  Do the features in your specification expose information about the
     underlying platform to origins?
Yes, refer to question 1.

08.  Does this specification allow an origin to send data to the underlying
     platform?
No.
The additions and corrections in this version do not affect this question.

09.  Do features in this specification enable access to device sensors?
Common sources of location information are explained in [Section 1. Introduction](https://www.w3.org/TR/geolocation/#introduction).
The additions and corrections in this version do not affect this question.

10.  Do features in this specification enable new script execution/loading mechanisms?
No.

11.  Do features in this specification allow an origin to access other devices?
No.

12.  Do features in this specification allow an origin some measure of control over a user agent's native UI?
No.

13.  What temporary identifiers do the features in this specification create or
     expose to the web?
[`watchIDs`](https://www.w3.org/TR/geolocation/#dfn-watchids)

Features in this version that may be of interest include:
- [Addition: Define units for accuracy](https://github.com/w3c/geolocation/commit/a30d713) ([#162](https://github.com/w3c/geolocation/pull/162))

14.  How does this specification distinguish between behavior in first-party and
     third-party contexts?
Please see [Section 2.7: Enabling the API in third-party contexts](https://www.w3.org/TR/geolocation/#enabling-the-api-in-third-party-contexts). This question is also discussed in [Section 3.1. User Consent](https://www.w3.org/TR/geolocation/#user-consent).
The additions and corrections in this version do not affect this question.

15.  How do the features in this specification work in the context of a browser’s
     Private Browsing or Incognito mode?
Yes. 
The additions and corrections in this version do not affect this question.

16.  Does this specification have both "Security Considerations" and "Privacy
     Considerations" sections?
Yes.

17.  Do features in your specification enable origins to downgrade default
     security protections?
No.

18.  What happens when a document that uses your feature is kept alive in BFCache
     (instead of getting destroyed) after navigation, and potentially gets reused
     on future navigations back to the document?
This API is [Using maximumAge as cache control](https://www.w3.org/TR/geolocation/#using-maximumage-as-cache-control).
There is a note at the end of the [request a position](https://www.w3.org/TR/geolocation/#dfn-request-a-position) algorithm. It describes what happens when a position update would be sent to a document that is not fully active.

19.  What happens when a document that uses your feature gets disconnected?
This API is [Using maximumAge as cache control](https://www.w3.org/TR/geolocation/#using-maximumage-as-cache-control).
Same as the answer to Question 18.

21.  Does your spec define when and how new kinds of errors should be raised?
Please see Section [10. GeolocationPositionError interface](https://www.w3.org/TR/geolocation/#position_error_interface).
The additions and corrections in this version do not affect this question.

23.  Does your feature allow sites to learn about the user's use of assistive technology?
No.

25.  What should this questionnaire have asked?
