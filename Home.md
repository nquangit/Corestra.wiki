**English** · [Tiếng Việt](VI-Home)

# Corestra wiki

Corestra is a Burp Suite extension for authorized web security testing. It turns captured requests into reusable multi-step flows, keeps sessions alive for live Burp traffic, and runs actor-isolated access-control tests with evidence and finding drafts.

New here? Start with [Getting Started](Getting-Started): install, a tour of every tab, and a first flow in ten minutes.

## Pick your task

| I want to… | Read |
| --- | --- |
| Install Corestra and learn the tabs | [Getting Started](Getting-Started) |
| Chain requests: login → get token → call API | [Flows and Steps](Flowise-Flows-and-Steps), then [Extract and Inject](Flowise-Extract-and-Inject) |
| Add a header or rule to every step, set default variables | [Flow settings](Flowise-Flows-and-Steps#flow-settings-shared-rules-and-default-variables) |
| Run a dev-captured flow on prod, send to a host an earlier step returned, set Host or SNI | [Target Rules](Flowise-Target-Rules) |
| Keep evidence of flow runs after a Burp restart, find it with Burp Search | [Organizer Evidence](Organizer-Evidence) |
| Hash, encode or reshape a value before sending it | [Values and Transforms](Flowise-Values-and-Transforms) |
| Retry, sleep, break or branch when a step fails | [Conditions and Errors](Flowise-Conditions-and-Errors) |
| Run a flow automatically when Repeater/Scanner sends a request | [Auto Trigger](Auto-Trigger) |
| Teach Corestra how an app logs in | [Authentication](Authentication), [Auth Recipes](Auth-Recipes) |
| Keep live Burp traffic logged in | [Session Handler](Session-Handler) |
| Send a request as Alice, Bob or Admin | [Choosing a Session](Choosing-a-Session) |
| Test IDOR / broken access control across users | [Access Testing Overview](Access-Testing-Overview) |
| Test one captured request as every other user in a few clicks | [Test this request as other actors](Access-Testing-Overview#test-this-request-as-other-actors) |
| Replay my browsing as other users automatically (Autorize-style) | [Shadow Replay](Shadow-Replay) |
| Test GraphQL operations, alias IDOR, or a WebSocket as several users | [GraphQL and WebSocket](GraphQL-and-WebSocket) |
| Set up OAuth 2.0 / OIDC login quickly | [Auth Recipes](Auth-Recipes#14-oauth-20--oidc-from-a-template) |
| Edit and replay requests with variables by hand | [Manual Testing](Manual-Testing) |
| Survive rate limits and WAF blocks | [Global Retry](Global-Retry) |
| Check what a Repeater request changed (balance, stock) with before/after probes | [Watch](Watch) |
| Change send mode, hotkeys, export the project | [Project Settings and Hotkeys](Project-Settings-and-Hotkeys) |
| See errors and what Corestra did, trace a cause | [Log](Log) |
| Understand how sessions, retries and actors behave by design | [FAQ](FAQ) |
| Fix something that does not work | [Troubleshooting](Troubleshooting) |

## Download

Latest release: [Corestra.jar](https://github.com/nquangit/Corestra/releases/latest/download/Corestra.jar) · Source: [nquangit/Corestra](https://github.com/nquangit/Corestra) · License: [RSCL-1.0](https://github.com/nquangit/Corestra/blob/main/LICENSE) (source-available)

Use Corestra only against applications you are authorized to test.
