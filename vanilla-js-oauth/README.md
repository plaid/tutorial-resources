# Vanilla-js-OAuth

### Overview

This is a starter app that is to be used with the Getting Started with OAuth and JavaScript [YouTube tutorial](https://www.youtube.com/watch?v=E0GwNBFVGik). It implements a very basic version of a Plaid-powered application using HTML/VanillaJS on the front end, and NodeJS/Express on the backend.

> **Note:** This sample works and correctly demonstrates the OAuth flow — that's the concept it's teaching. For simplicity it fetches transactions with the legacy `/transactions/get` endpoint and the deprecated `category` field. In a production app you would instead use [`/transactions/sync`](https://plaid.com/docs/transactions/sync-migration/) with `personal_finance_category` — see the [`transactions`](../transactions) sample and the [Transactions Sync video](https://youtu.be/Pin0-ceDKcI).

### Running the app

If you want the most complete instructions for running the app, please follow along with the video tutorial linked above.

#### Clone the repo

Clone the tutorial resources repo to your machine and cd into the project's start directory:

```bash
git clone https://github.com/plaid/tutorial-resources && cd tutorial-resources/vanilla-js-oauth/start/
```

#### Set up your environment

This app is designed to be used with Node 16 or higher. For information on installing Node, see [How to install Node.js](https://nodejs.org/en/download), and consider using [nvm](https://github.com/nvm-sh/nvm) to easily switch between Node versions.

#### Install dependencies

Install the necessary dependencies:

```bash
npm install
```

#### Equip the app with credentials

Copy the included **.env.example** to a file called **.env**.

```bash
cp .env.example .env
```

Fill out the contents of the **.env** file with the [client ID and Sandbox secret in your Plaid dashboard](https://dashboard.plaid.com/developers/keys). Don't place quotes around the credentials. Use the "Sandbox" secret when setting the `PLAID_SECRET` variable.

Before running the `finished` app, add `http://localhost:8000/oauth-return.html` to **Allowed redirect URIs** on the [API page](https://dashboard.plaid.com/developers/api) of the Plaid Dashboard.

#### Start the server

Start the app by running the following command:

```bash
npm start
```

The server will start running on port 8000. To use the app, navigate to `localhost:8000` in your browser.

### Troubleshooting

#### MISSING_FIELDS error

If you encounter a **MISSING_FIELDS** error, it's possible you did not properly fill out the **.env** file. Be sure to add your client ID and Sandbox secret to the corresponding variables in the file.
