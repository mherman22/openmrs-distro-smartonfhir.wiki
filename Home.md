# SMART on FHIR for OpenMRS

The OpenMRS Reference Application 3.x with **Keycloak 26** as its authorization server and a SMART
application that launches from a patient's chart already holding that patient's record. Targets
SMART App Launch 2.x.

**The documentation lives in the repository, not here**, so that a change to the compose file or the realm
and the change to its explanation are one commit and one review. This page is the index.

## Start here

| | |
|---|---|
| [SMART on FHIR with OpenMRS](https://github.com/mherman22/openmrs-distro-smartonfhir/blob/main/docs/smart-on-fhir-with-openmrs.md) | What SMART solves, which component answers which question, why the launch shows no login page, what the scopes mean, and what is not finished. Read this first. |
| [README](https://github.com/mherman22/openmrs-distro-smartonfhir/blob/main/README.md) | `docker compose up -d`, what a first run needs from you, and how every piece is configured. |
| [Adding a SMART app](https://github.com/mherman22/openmrs-distro-smartonfhir/blob/main/docs/adding-a-smart-app.md) | The task most people arrive wanting: register a client with Keycloak, declare the app in five variables, check the server took it, launch it, and what each refusal message means. |

## The launches, photographed

Both walkthroughs are captured against a running stack, and every hop quotes the request and response it
actually produced — credentials redacted, shape kept.

| | |
|---|---|
| [An EHR launch](https://github.com/mherman22/openmrs-distro-smartonfhir/blob/main/docs/ehr-launch.md) | From the chart to the application holding the patient. Six hops, and the fourth is the one people ask about. |
| [A standalone launch](https://github.com/mherman22/openmrs-distro-smartonfhir/blob/main/docs/standalone-launch.md) | The same handshake started from a bookmark, where the authorization server has to ask which patient. |
| [Architecture](https://github.com/mherman22/openmrs-distro-smartonfhir/blob/main/docs/architecture.md) | The containers, sequence diagrams of both flows, and what authenticates what. |
| [ARTIFACTS.md](https://github.com/mherman22/openmrs-distro-smartonfhir/blob/main/ARTIFACTS.md) | Every committed binary, the commit it was built from, and how to replace it. |

## Quick answers

- **Why is there no Keycloak login page?** Authentication happens during the launch, not at OpenMRS
  login. Keycloak delegates to OpenMRS, which reads its own session cookie and signs an assertion. Take
  the cookie away and Keycloak asks for a password.
- **How is the module configured?** Entirely by `OMRS_EXTRA_SMART_*` variables in `docker-compose.yml`,
  which the image turns into `smart.*` runtime properties. There are no configuration files: the
  authorization server, the launch secret and the launchable apps are all properties. The secret stays
  in `.env` rather than in the compose file, because this repository is public.
- **How do I add an app?** Five variables and a container recreate — see *Adding a SMART app* above.
  `{openmrs}/ms/smartApps` then shows an administrator what registered and what was refused.
- **Why are the scopes not enforced?** fhir2 offers no supported way for another module to contribute a
  HAPI interceptor. The prerequisite — a token that names its patient — is in place.
- **The launch button is missing.** The frontend module has to be *in the app shell*, which is decided
  when the image is built rather than at runtime.

## The repositories this assembles

| | |
|---|---|
| [openmrs-module-smartonfhir](https://github.com/mherman22/openmrs-module-smartonfhir) | discovery, bearer tokens, launch handles |
| [openmrs-contrib-keycloak-smart-auth](https://github.com/mherman22/openmrs-contrib-keycloak-smart-auth) | Keycloak's SMART OAuth2 extensions |
| [openmrs-contrib-keycloak-auth](https://github.com/mherman22/openmrs-contrib-keycloak-auth) | OpenMRS users as Keycloak's user store |
| [openmrs-esm-smart-app-launch-app](https://github.com/mherman22/openmrs-esm-smart-app-launch-app) | the chart action and the patient picker |
| [openmrs-smart-vitals-reviews-app](https://github.com/mherman22/openmrs-smart-vitals-reviews-app) | the SMART application itself, consumed as a published image |

The module's work is in review upstream as a stack of six pull requests against
`openmrs/openmrs-module-smartonfhir` — #35, then #29 through #33. Until they land, cloning the
`openmrs/…` repositories gives the pre-upgrade Keycloak 14 code, which is why the links above point at
the forks.
