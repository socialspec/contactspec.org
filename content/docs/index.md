---
layout: docs
title: Documentation
description: "Public contact information, wherever people follow you."
visibility: unlisted
---

## Standards {#standards}

The SocialSpec project is a documentation initiative.
Our motto is <mark>documentation _first_, open source software _second_</mark>.
In other words, we would rather document conventions that leverage existing open standards than invent new ones.

ContactSpec builds on the following open standards.

**Well-Known URIs**
: RFC 8615 defines the `/.well-known/` URI framework; ContactSpec uses `/.well-known/contact.vcf` as a predictable discovery location.

  <learn-more ht-block href='https://www.rfc-editor.org/rfc/rfc8615'></learn-more>

**vCard**
: A standard format for contact information; ContactSpec uses vCard 3.0 or newer to share public ways to get in touch.

  <learn-more ht-block href='https://www.rfc-editor.org/rfc/rfc6350'></learn-more>

## Specification {#specification}

### For Publishers {#publishers}

From personal websites to CMS platforms: publish a small file on your existing website.

#### Requirements {#publishing-requirements}

1.  Create a `contact.vcf` file using vCard 3.0 or newer

2.  Publish it at `/.well-known/contact.vcf`

#### Example {#publishing-example}

```text
BEGIN:VCARD
VERSION:4.0
FN:Jordan Doe
EMAIL;PREF=1:hello@jordandoe.com
SOCIALPROFILE;SERVICE-TYPE=iMessage;VALUE=text:hello@jordandoe.com
SOCIALPROFILE;SERVICE-TYPE=FaceTime;VALUE=text:hello@jordandoe.com
URL:https://jordandoe.com
END:VCARD
```

#### Recommendations {#publishing-recommendations}

<details-list name='publishing-recommendations'>

Allow [cross-origin requests (CORS)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)
: Serve the file with the `Access-Control-Allow-Origin: *` HTTP response header so web apps can retrieve the vCard file using client-side JavaScript.

  ```plaintext
  Access-Control-Allow-Origin: *
  ```

Serve the file with the `Content-Type: text/vcard` HTTP response header
: Providing Content-Type headers helps applications reliably identify and process vCard files.

  ```plaintext
  Content-Type: text/vcard; charset=utf-8
  ```

Publish only contact details you intend to make public
: The vCard file is publicly accessible to applications that retrieve it.

Use [vCard 4.0](https://www.rfc-editor.org/rfc/rfc6350)
: vCard 4.0 and its extensions provide standardized properties for more types of contact information, including social profiles.

<span id="social-profile-mappings">Use the ContactSpec social profile mappings</span>
: Use the following recommended mappings to publish social profile information in [vCard 3.0](https://www.rfc-editor.org/rfc/rfc2426) or [vCard 4.0](https://www.rfc-editor.org/rfc/rfc6350). The examples show the experimental `X-SOCIALPROFILE` convention and the [`SOCIALPROFILE` property](https://www.rfc-editor.org/rfc/rfc9554#section-3.5) standardized for vCard 4.0.

  **iMessage**
  : vCard 3.0

    ```text
    X-SOCIALPROFILE;TYPE=iMessage;X-USER=jordan@example.com:x-apple:jordan@example.com
    ```

    vCard 4.0

    ```text
    SOCIALPROFILE;SERVICE-TYPE=iMessage;VALUE=text:jordan@example.com
    ```

  **FaceTime**
  : vCard 3.0

    ```text
    X-SOCIALPROFILE;TYPE=FaceTime;X-USER=jordan@example.com:x-apple:jordan@example.com
    ```

    vCard 4.0

    ```text
    SOCIALPROFILE;SERVICE-TYPE=FaceTime;VALUE=text:jordan@example.com
    ```

  **Signal**
  : vCard 3.0

    ```text
    X-SOCIALPROFILE;TYPE=Signal;X-USER=jordan.01:x-apple:jordan.01
    ```

    vCard 4.0

    ```text
    SOCIALPROFILE;SERVICE-TYPE=Signal;VALUE=text:jordan.01
    ```

  **WhatsApp**
  : vCard 3.0

    ```text
    X-SOCIALPROFILE;TYPE=WhatsApp:https://wa.me/15550100100
    ```

    vCard 4.0

    ```text
    SOCIALPROFILE;SERVICE-TYPE=WhatsApp:https://wa.me/15550100100
    ```

  **LinkedIn**
  : vCard 3.0

    ```text
    X-SOCIALPROFILE;TYPE=LinkedIn:https://www.linkedin.com/in/jordan
    ```

    vCard 4.0

    ```text
    SOCIALPROFILE;SERVICE-TYPE=LinkedIn:https://www.linkedin.com/in/jordan
    ```

  **Facebook**
  : vCard 3.0

    ```text
    X-SOCIALPROFILE;TYPE=Facebook:https://www.facebook.com/jordan
    ```

    vCard 4.0

    ```text
    SOCIALPROFILE;SERVICE-TYPE=Facebook:https://www.facebook.com/jordan
    ```

  **YouTube**
  : vCard 3.0

    ```text
    X-SOCIALPROFILE;TYPE=YouTube:https://www.youtube.com/@jordan
    ```

    vCard 4.0

    ```text
    SOCIALPROFILE;SERVICE-TYPE=YouTube:https://www.youtube.com/@jordan
    ```

  **X (Twitter)**
  : vCard 3.0

    ```text
    X-SOCIALPROFILE;TYPE=Twitter:https://x.com/jordan
    ```

    vCard 4.0

    ```text
    SOCIALPROFILE;SERVICE-TYPE=Twitter:https://x.com/jordan
    ```

  **Instagram**
  : vCard 3.0

    ```text
    X-SOCIALPROFILE;TYPE=Instagram:https://www.instagram.com/jordan/
    ```

    vCard 4.0

    ```text
    SOCIALPROFILE;SERVICE-TYPE=Instagram:https://www.instagram.com/jordan/
    ```

  **Snapchat**
  : vCard 3.0

    ```text
    X-SOCIALPROFILE;TYPE=Snapchat:https://www.snapchat.com/add/jordan
    ```

    vCard 4.0

    ```text
    SOCIALPROFILE;SERVICE-TYPE=Snapchat:https://www.snapchat.com/add/jordan
    ```

  **Mastodon**
  : vCard 3.0

    ```text
    X-SOCIALPROFILE;TYPE=Mastodon:https://example.com/@jordan
    ```

    vCard 4.0

    ```text
    SOCIALPROFILE;SERVICE-TYPE=Mastodon:https://example.com/@jordan
    ```

  **TikTok**
  : vCard 3.0

    ```text
    X-SOCIALPROFILE;TYPE=TikTok:https://www.tiktok.com/@jordan
    ```

    vCard 4.0

    ```text
    SOCIALPROFILE;SERVICE-TYPE=TikTok:https://www.tiktok.com/@jordan
    ```

  **Bluesky**
  : vCard 3.0

    ```text
    X-SOCIALPROFILE;TYPE=Bluesky:https://bsky.app/profile/jordan.example.com
    ```

    vCard 4.0

    ```text
    SOCIALPROFILE;SERVICE-TYPE=Bluesky:https://bsky.app/profile/jordan.example.com
    ```

  **HyperTexting**
  : vCard 3.0

    ```text
    X-SOCIALPROFILE;TYPE=HyperTexting:htxt://jordandoe.com
    ```

    vCard 4.0

    ```text
    SOCIALPROFILE;SERVICE-TYPE=HyperTexting:htxt://jordandoe.com
    ```

</details-list>

### For Subscribers {#subscribers}

From RSS feed readers to next-generation social experiences: discover and use the information websites share.

#### Requirements {#subscribing-requirements}

1.  Fetch `/.well-known/contact.vcf` with an HTTP GET request

2.  Parse the response with a vCard library that supports versions 3.0 and 4.0

#### Example {#subscribing-example}

```plaintext
GET https://jordandoe.com/.well-known/contact.vcf
Accept: text/vcard
```

#### Recommendations {#subscribing-recommendations}

<details-list name='subscribing-recommendations'>

Accept valid vCard regardless of its HTTP `Content-Type` header
: HTTP `Content-Type` headers may be missing, or may contain unexpected values.
  Processing valid vCard regardless of `Content-Type` headers will provide a more reliable discovery experience for end users.

Support the [ContactSpec social profile mappings](#social-profile-mappings)
: Recognizing equivalent vCard 3.0 and 4.0 properties helps applications provide a consistent experience regardless of which version a website publishes.

Use contact methods to offer appropriate actions
: For example, an email address can become a `mailto:` link.

Display contact methods in a Contact tab or another profile view
: Present contact information in a way that will be familiar to users of popular social media apps.

</details-list>

## Apps {#apps}

Apps and publishing platforms with support for ContactSpec.

**Micro.blog**
: Publishes ContactSpec contact cards through its SocialSpec integration.

  <learn-more ht-block href='https://help.micro.blog/t/socialspec/4507'></learn-more>

**WordPress (Plugin)**
: The SocialSpec plugin publishes this API from a WordPress website.

  <learn-more ht-block href='https://github.com/pfefferle/wordpress-socialspec/'></learn-more>

**Social Browser**
: The Social Browser (@sodir.org) profile browser supports ContactSpec.

  <learn-more ht-block href='https://sodir.org'></learn-more>

Know another app that supports ContactSpec? [Suggest an addition](https://github.com/socialspec/contactspec.org/issues).

## FAQ {#faq}

Frequently asked questions about the ContactSpec API.

<details-list name='faq'>

**What is this?**
: ContactSpec is part of the [SocialSpec](https://socialspec.org) family of APIs for social engagement on the world wide web.
  Each of the SocialSpec APIs can be implemented independent of one another. 
  They are single-purpose, single-file, and single-request APIs.

**Why vCard?**
: vCard already describes names, addresses, websites, and other contact methods. Existing libraries and address books understand the format.

**Why not scrape a contact page?**
: Contact pages vary in structure. A vCard provides explicit fields at a predictable location so apps can use the details you choose to share.

**Does this send direct messages?**
: ContactSpec publishes contact methods. The app uses those methods to connect you, for example by opening your email client.

**Why `/.well-known/contact.vcf`?**
: Well-known URIs provide predictable discovery endpoints.
  Learn more about [why the SocialSpec APIs use well-known URIs](https://socialspec.org/news/why-well-known-uris/) on the SocialSpec news feed.

**Why isn't CORS required?**
: Native apps and server-side applications can retrieve the vCard file without CORS.
  Allowing CORS enables web apps to retrieve the file using client-side JavaScript.

</details-list>

Have a question that isn’t answered here? [Ask us on GitHub](https://github.com/socialspec/contactspec.org/issues).

## Troubleshooting {#troubleshooting}

<!-- Start with the validator to inspect what your website publishes, then check these common implementation issues. -->
<!-- [Start with the validator](https://socialspec.org/validator) -->

Coming soon.
