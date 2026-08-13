# HIRTA Kiosk

<a name="readme-top"></a>



<!-- PROJECT LOGO -->
<br />
<div align="center">

  <h3 align="center">HIRTA Kiosk</h3>

  <p align="center">
    Documentation for Health Connector's Wayfinding Kiosk interface and backend.
  </p>
</div>



<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">Product Overview</a>
      <ul>
        <li><a href="#focus-of-the-product">Focus of the Product</a></li>
        <li><a href="#dev-community">Dev Community</a></li>
        <li><a href="#stakeholders">Project Stakeholders</a></li>
      </ul>
    </li>
    <li>
      <a href="#product-design">Product Design</a>
      <ul>
        <li><a href="#data-access">Data Access</a></li>
        <li><a href="#data-management">Data Management</a></li>
        <li><a href="#data-storage">Data Storage</a></li>
        <li><a href="#user-interface">User Interface</a></li>
      </ul>
    </li>
    <li><a href="#tech-stack">Tech Stack</a></li>
    <li><a href="#deployment">Deployment</a></li>
      <ul>
        <li><a href="#software-environment">Software Environment</a></li>
        <li><a href="#hardware">Hardware</a></li>
        <li><a href="#cloud-infrastructure">Cloud Infrastructure</a></li>
      </ul>
    <!-- <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li> -->
    <li><a href="#reference-links">Reference Links</a></li>
    <!-- <li><a href="#acknowledgments">Acknowledgments</a></li> -->
  </ol>
</details>

<!-- ABOUT THE PROJECT -->
## Product Overview


### Focus of the Product

The Heart of Iowa Regional Transit Agency (HIRTA) was awarded a Phase 2 and Phase 3 agreement of the ITS4US Program for its proposed concept “Health Connector for the Most Vulnerable: Bridging the Gap Between Healthcare and Transportation” (Health Connector) by the United States Department of Transportation (USDOT). The goal of this project was to implement a scalable and replicable solution that enables inclusive access to non-emergency medical transportation for all populations and their caregivers by resolving transportation access barriers with the use of advanced technologies

Health Connector is an innovative solution that addresses various bottlenecks associated with transportation access to healthcare for HIRTA communities. Some of these challenges are key reasons behind missed appointments or the unacceptable level of preventive or as-needed healthcare in the HIRTA service area. 

The HIRTA Kiosk is an open-source product that allows patients to book transportation from a healthcare appointment through Health Connector and check on their ride status via a physical kiosk located within a partner healthcare facility. This product includes both a user interface and backend software that interfaces with HIRTA's transportation management system (MOD Platform TMS, also referred to as Via's Operations Center (VOC)) API. The purpose of this product is to provide an alternative method for booking rides from a healthcare appointment for travelers that may not have access to the Health Connector application.

Further documentation on the design of this system and deployment will continue to be published on the [USDOT's ITS4US Publications webpage](https://its.dot.gov/its4us/htm/publications.htm).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Dev Community

The following vendors were involved in the deployment of this product:

* [Via](https://ridewithvia.com/): Provider of the transportation management software (MOD Platform TMS) used by HIRTA for booking and managing ride operations.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Stakeholders

The intended audience for this middleware product includes, but is not limited to, transit operators, transit funders, healthcare providers, Medicaid, and healthcare transportation providers. While this application is specifically configured for HIRTA operations and the documentation is specific for HIRTA's deployment, it is intended to provide a general guideline for how the application could be modified for custom development or used as a basis for the development of a similar type of application for another agency or transit provider. The code and deployment instructions are specific to HIRTA's deployment with the selected vendors. Adaption of this application and/or custom development will require contractual agreements with the vendors specified above and coordination for provider-specific configurations.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- GETTING STARTED -->
## Product Design

### Data Access

The kiosk accesses rider and trip data through the MOD Platform TMS API. Steps to access this APIs and further documentation are described below.

#### Via

The [ViaAPI](https://developer.ridewithvia.com/) is used to book and manage rides (the TMS) received via the middleware and originally from Lyft. The process for gaining access to this API includes:

1. Open a ticket with Via support for credentials for authentication for OAuth2, access to the Via Operations Center (VOC) and Via's Postman collection of the ViaAPI endpoints
2. Authenticate using OAuth2 with ViaAPI.
3. Provide secure URL for webhooks to receive status change updates and set up a listener port for the URL.
4. Get access to the VOC for testing API calls and status updates.

### User Interface
<img width="956" alt="Welcome_Page" src="https://github.com/HIRTA-HC/HC-Kiosk/assets/171157016/1c21004f-3df4-470a-a444-d17ce5dce687">
*Health Connector kiosk welcome page where a rider can book a ride or check a ride status*

![Kiosk login screen](https://github.com/HIRTA-HC/HC-Kiosk/assets/171157016/8f603719-9e4f-43b0-8b4f-4eb09d9c3ff7)
*Book trip login screen for Health Connector Kiosk*

## Repo Contents

- [Architecture](https://github.com/HIRTA-HC/HC-Kiosk/blob/main/documentation/architecture.md) — how the pieces fit together
- [Setup](https://github.com/HIRTA-HC/HC-Kiosk/blob/main/documentation/setup.md) — get a local dev environment running
- [Deployment](https://github.com/HIRTA-HC/HC-Kiosk/blob/main/documentation/deployment.md) — deploy the CDK stack and publish the frontend
- [Frontend](https://github.com/HIRTA-HC/HC-Kiosk/blob/main/documentation/frontend.md) — Angular app structure and key flows
- [Backend](https://github.com/HIRTA-HC/HC-Kiosk/blob/main/documentation/backend.md) — Lambda handlers, API routes, and data storage
- [User Guide](https://github.com/HIRTA-HC/HC-Kiosk/blob/main/documentation/user-guide/README.md) — how kiosk operators and riders use the app

## Repo layout

| Path | Purpose |
|---|---|
| `frontend/` | Angular kiosk UI |
| `lambda/` | Backend Lambda source (`health_connector.py` is the active handler) |
| `health_connector_cdk/` | AWS CDK stack definition |
| `app.py` | CDK app entry point / environment selection |
| `website/dist/` | Built frontend assets staged for S3 deployment |
| `Kiosk_setup.txt` | Original raw setup notes (superseded by [setup.md](https://github.com/HIRTA-HC/HC-Kiosk/blob/main/documentation/setup.md)) |

## Reference Links

HIRTA ITS4US: [https://www.ridehirta.com/its4us](https://www.ridehirta.com/its4us)

Health Connector Site: [https://www.transithealthconnector.org](https://www.transithealthconnector.org)

USDOT ITS4US: [https://www.its.dot.gov/its4us/index.htm](https://www.its.dot.gov/its4us/index.htm)


