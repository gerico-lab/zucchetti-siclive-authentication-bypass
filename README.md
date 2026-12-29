# Zucchetti Centro Sistemi Spa - SicLive - Vulnerability Disclosure

During a Customer engagement, we identified the use of [SicLive](https://www.zcscloud.it/software-cespiti-sic-live) (release 26.1) within the target perimeter.

We conducted a black-box assessment, with no prior knowledge of the environment nor valid credentials. The assessment highlighted an authentication bypass vulnerability, allowing us to **access the application with only knowledge of the target username, *no password required***.

## Table of contents

 * [1. Environment](#1-environment)
 * [2. Technical details](#2-technical-details)
   * [2.1. Authentication bypass](#21-authentication-bypass)
 * [3. Disclosure](#3-disclosure)

## 1. Environment

Test was performed on production environment on [SicLive](https://www.zcscloud.it/software-cespiti-sic-live) release 26.1 as deployed by the customer. No credentials have been provided.

## 2. Technical details

### 2.1. Authentication bypass

An authentication bypass exists in Zucchetti Centro Sistemi SicLive release 26.1 on `/Login.aspx` due to improper validation of user supplied input in `U00` parameter.

> **Note**: you need to know at least a valid username...or guess one...

#### Description

In order to identify potential parameters that can be used in HTTP requests to the `/Login.aspx` page through fuzzing techniques, a dedicated wordlist was created. This wordlist was constructed by concatenating alphanumeric characters (e.g. “a”, “aa”, “aaa”, etc.). The parameter `U00` was identified using this method.

Entering a non-numeric value for the “new” `U00` parameter (e.g., `u00=a`) resulted in an unhandled application error (System.FormatException), as you can see from this screenshot of the interception made with Burp:

![System.FormatException error](/img/1-System.FormatException-error.png)

The error page exposes the portion of source code generating the error (file "Login.aspx.cs"), revealing part of the underlying authentication logic. From this portion of source code, it emerges that the boolean variable `ForzaLogin`, which determines the authentication outcome, is calculated as follows:

```csharp
Int32 Mo = ((DateTime.Now.TimeOfDay.Hours * 60) + DateTime.Now.TimeOfDay.Minutes);
Int32 Prima = Convert.ToInt32(Request.QueryString["U00"]);
ForzaLogin = (Mo - Prima) < 30;
```

where:
 * `Mo` represents the minutes elapsed since midnight at the time of the request (a value between 0 and 1439)
 * `Prima` corresponds to the value provided via the `U00` parameter.

By setting the `U00` parameter to a sufficiently high value — greater than 1439, such as 8800 — the difference `Mo - Prima` is always negative (and thus always less than 30), forcing the `ForzaLogin` value to “true” regardless of the request time.
So, we can try to send a request like the following:

```
GET /SicLive/Login.aspx?U00=8800
```

But the application suggest that the username is invalid (“L’utente è inesistente o disabilitato”), as you can see in the following screenshot:

!["The user does not exist or is disabled" error](/img/2-The_user_does_not_exist_or_is_disabled-error.png)

Indeed, no username was provided to the application.

Continuing the analysis of potential parameters for the `/Login.aspx` page, the parameter `u10u` - used by the application to specify the username - was identified.

By submitting an arbitrary value (e.g., `u10u=test`), the application returned the message "L'utente test è inesistente o disabilitato" (The test user does not exist or is disabled.), as shown in the following screenshot.

!["The test user does not exist or is disabled" error](/img/3-The_test_user_does_not_exist_or_is_disabled-error.png)

If a valid username is known, the following request can be made:

```
GET /SicLive/Login.aspx?U00=8800&u10u=<valid_username>
```

The server responds with a redirect containing a session token passed via GET, as shown in the following screenshot:

![Redirect with session token in GET](/img/4-redirect_with_session_token_in_GET.png)

At this point, you can access the home page using the obtained token and are automatically logged in with the provided username, as shown in the following screenshot:

![Homepage view](/img/5-Home_page_view.png)

It is now possible to navigate the application, impersonating the user “<valid_username>”, without having performed any authentication. The application associated the new user session with the `ASP.NET_SessionID` cookie already set by the first iteration. So, you can go to the main page by providing the username in the request, as per the normal navigation flow, to be authenticated and browse the site:

```
http[s]://<IP_or_domain[:port]>/SicLive/Live/Main.aspx?Ute=<valid_username>
```

As you can see in the following screenshot:

![Full site navigation with the initial cookie](/img/6-Full-site-navigation-with-the-initial-cookie.png)

## 3. Disclosure

We’ve decided to follow the industry standard 90 days responsible disclosure process; here’s the timeline:

 * **September 28, 2026**: Sent initial report to Zucchetti.
 * **October 5, 2026**: The Group CISO thanks us and tells us that he has forwarded the report to the company that manages the software. 
