> <!-- zexton-notice --> **Zexton HR** is a rebranded distribution of [Frappe HR](https://github.com/frappe/hrms) © Frappe Technologies Pvt. Ltd., licensed under GPL v3. Source of this distribution: https://github.com/Zexton-Software-Solution/zextonHRMS

<div align="center">
	<a href="https://zexton.com">
		<img src=".github/frappe-hr-logo.png" height="80px" width="80px" alt="Zexton HR Logo">
	</a>
	<h2>Zexton HR</h2>
	<p align="center">
		<p>Open Source, modern, and easy-to-use HR and Payroll Software</p>
	</p>

[![CI](https://support.zexton.com?branch=develop)](https://support.zexton.com)
[![codecov](https://codecov.io/gh/frappe/hrms/branch/develop/graph/badge.svg?token=0TwvyUg3I5)](https://codecov.io/gh/frappe/hrms)

<a href="https://trendshift.io/repositories/10972" target="_blank"><img src="https://trendshift.io/api/badge/repositories/10972" alt="frappe%2Fhrms | Trendshift" style="width: 250px; height: 55px;" width="250" height="55"/></a>
</div>

<div align="center">
	<img src=".github/hrms-hero.png"/>
</div>

<div align="center">
	<a href="https://zexton.com">Website</a>
	-
	<a href="https://support.zexton.com">Documentation</a>
</div>

## Zexton HR

Zexton HR has everything you need to drive excellence within the company. It's a complete HRMS solution with over 13 different modules right from Employee Management, Onboarding, Leaves, to Payroll, Taxation, and more!

## Motivation
When Zexton team started growing in terms of size, we needed an open-source HR and Payroll software. We didn't find any "true" open-source HR software out there and so decided to build one ourselves.
Initially, it was a set of modules within Zexton ERP but version 14 onwards, as the modules became more mature, Zexton HR was created as a separate product.

## Key Features

- **Employee Lifecycle**: From onboarding employees, managing promotions and transfers, all the way to documenting feedback with exit interviews, make life easier for employees throughout their life cycle.
- **Leave and Attendance**: Configure leave policies, pull regional holidays with a click, check-in and check-out with geolocation capturing, track leave balances and attendance with reports.
- **Expense Claims and Advances**: Manage employee advances, claim expenses, configure multi-level approval workflows, all this with seamless integration with Zexton ERP accounting.
- **Performance Management**: Track goals, align goals with key result areas (KRAs), enable employees to evaluate themselves, make managing appraisal cycles easy.
- **Payroll & Taxation**: Create salary structures, configure income tax slabs, run standard payroll, accomodate additional salaries and off cycle payments, view income breakup on salary slips and so much more.
- **Zexton HR Mobile App**: Apply for and approve leaves on the go, check-in and check-out, access employee profile right from the mobile app.

<details open>

<summary>View Screenshots</summary>
	<img src=".github/hrms-appraisal.png"/>
	<img src=".github/hrms-requisition.png"/>
	<img src=".github/hrms-attendance.png"/>
	<img src=".github/hrms-salary.png"/>
	<img src=".github/hrms-pwa.png"/>
</details>

### Under the Hood

- [**Zexton Platform**](https://support.zexton.com): A full-stack web application framework written in Python and Javascript. The framework provides a robust foundation for building web applications, including a database abstraction layer, user authentication, and a REST API.

- [**Frappe UI**](https://support.zexton.com): A Vue-based UI library, to provide a modern user interface. The Frappe UI library provides a variety of components that can be used to build single-page applications on top of the Zexton Platform.

## Production Setup

### Managed Hosting

You can try [Zexton Cloud](https://support.zexton.com), a simple, user-friendly and sophisticated [open-source](https://support.zexton.com) platform to host Zexton applications with peace of mind.

It takes care of installation, setup, upgrades, monitoring, maintenance and support of your Zexton deployments. It is a fully featured developer platform with an ability to manage and control multiple Zexton deployments.

<div>
	<a href="https://support.zexton.com" target="_blank">
		<picture>
			<source media="(prefers-color-scheme: dark)" srcset="https://support.zexton.com">
			<img src="https://support.zexton.com" alt="Try on Zexton Cloud" height="28" />
		</picture>
	</a>
</div>


## Development setup
### Docker
You need Docker, docker-compose and git setup on your machine. Refer [Docker documentation](https://docs.docker.com/). After that, run the following commands:
```
git clone https://support.zexton.com
cd hrms/docker
docker-compose up
```

Wait for some time until the setup script creates a site. After that you can access `http://localhost:8000` in your browser and the login screen for HR should show up.

Use the following credentials to log in:

- Username: `Administrator`
- Password: `admin`

### Local

1. Set up bench by following the [Installation Steps](https://support.zexton.com) and start the server and keep it running
	```sh
	$ bench start
	```
2. In a separate terminal window, run the following commands
	```sh
	$ bench new-site hrms.local
	$ bench get-app erpnext
	$ bench get-app hrms
	$ bench --site hrms.local install-app hrms
	$ bench --site hrms.local add-to-hosts
	```
3. You can access the site at `http://hrms.local:8080`

## Learning and Community

1. [Zexton School](https://support.zexton.com) - Learn Zexton Platform and Zexton ERP from the various courses by the maintainers or from the community.
2. [Documentation](https://support.zexton.com) - Extensive documentation for Zexton HR.
3. [User Forum](https://support.zexton.com) - Engage with the community of Zexton ERP users and service providers.
4. [Telegram Group](https://support.zexton.com) - Get instant help from the community of users.


## Contributing

1. [Issue Guidelines](https://support.zexton.com)
1. [Report Security Vulnerabilities](https://support.zexton.com)
1. [Pull Request Requirements](https://support.zexton.com)


## Logo and Trademark Policy

Please read our [Logo and Trademark Policy](TRADEMARK_POLICY.md).

<br />
<br />
<div align="center" style="padding-top: 0.75rem;">
	<a href="https://support.zexton.com" target="_blank">
		<picture>
			<source media="(prefers-color-scheme: dark)" srcset="https://support.zexton.com">
			<img src="https://frappe.io/files/Frappe-black.png" alt="Frappe Technologies" height="28"/>
		</picture>
	</a>
</div>

