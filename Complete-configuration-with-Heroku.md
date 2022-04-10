This isn't hard to set up but since there is so much connectivity back and forth between our application and Github, it's easiest if you do this in this exact order.

This guide is partially based on the upstream edgedb/cla-bot guide but it's streamlined to the complete setup necessary for the CPython use case, running the `Dockerfile.cpython` image on Heroku.

## Create a hosted Postgres instance
Create a new Heroku app, [add Postgres to it](https://elements.heroku.com/addons/heroku-postgresql). This will set up a config var called `DATABASE_URL`. On your local box, clone this repository and create a `.env` file in it with `DATABASE_URL=postgres://...` in it. Also add the following:
- `PORT=3000` because Heroku uses this environment variable to randomly assign the frontend port to your container,
- `EDGEDB_DATABASE=edgedb` because Heroku Postgres doesn't allow creating multiple databases in a single Heroku Postgres instance.

We'll be adding more values to this file as we go. This will enable us to run the application locally. We'll be adding the keys incrementally throughout this guide so don't worry about the ones you don't have yet. In the end my file contains the following keys:
- `DATABASE_URL=postgres://...`
- `SERVER_URL=https://domain.com`
- `GITHUB_APPLICATION_ID=1234`
- `GITHUB_OAUTH_APPLICATION_ID=lv1.1234abcd...`
- `GITHUB_OAUTH_APPLICATION_SECRET=1234abcd1234abcd...`
- `GITHUB_RSA_PRIVATE_KEY_SOURCE="-----BEGIN RSA PRIVATE KEY-----\n..."`
- `SECRET=********`
- `EDGEDB_DATABASE=edgedb`
- `PORT=3000`

## Set up ngrok or something similar to expose HTTPS for your locally running CLA bot Docker image to the Internet.

There's many moving parts here so tt's easier to set everything up locally first and only run it on Heroku once you set up the Github part. So:
- go to ngrok.com,
- create an account,
- download ngrok to your machine and authenticate,
- set up a sub-domain on ngrok.com (in "Endpoints" / "Domains") like "cpython-clabot",
- run ngrok on your computer like `ngrok http --region=us --hostname=cpython-cla.ngrok.io 3000`. Keep it running.

In your `.env` file add your base HTTPS URL without the trailing slash as `SERVER_URL`.

This allows you to serve whatever is on your port 3000 to the Internet under a stable domain which will be very handy. Additionally, this automatically supports HTTPS which we need to test: all this connectivity is pretty brittle.

## Create a personal Github App

Go to your personal Github Settings, find "Developer Settings" and click "New GitHub App". This one app will serve as both the OAuth app and the bot application that comments on PRs. Set:
- Name to something descriptive like "CPython CLA Bot",
- Homepage to the home page of your organization like "https://python.org/",
- Callback URL to your ngrok URL (note: no slash at the end!), like "https://cpython-cla.ngrok.io",
- don't check "Request user authorization (OAuth) during installation,
- don't put anything in Setup URL,
- don't check "Redirect on update",
- uncheck "Webhook active" and don't specify the Webhook URL and secret -- we will set this up separately,
- in Repository permissions set:
  - Metadata to read-only (that's the default),
  - Pull requests to read-write,
  - Commit statuses to read-write;
- in Organization permissions set:
  - Members to read-only;
- in User permissions set:
  - Email Addresses to read-only;
- set "where can this GitHub app be installed" to "Only on this account".

Click "Create GitHub app". Now you need some additional setup:
- in "General" copy the value of "App ID" to your `.env` as `GITHUB_APPLICATION_ID`,
- in "General" copy the value of "Client ID" to your `.env` as `GITHUB_OAUTH_APPLICATION_ID`,
- in "General" click on "Generate a new client secret",
- copy it to your `.env` file as `GITHUB_OAUTH_APPLICATION_SECRET`,
- in "General" click on "Generate a private key" and download it,
- `.env` files for `docker run` usage don't support multiline values but `Dockerfile.cpython`'s entrypoint has a workaround for that so run:
  - `❯ python3 -c 't = open(".local/cpython-cla-bot.2022-02-10.private-key.pem").read(); print(repr(t).replace("\'", "\""))'`
  - now copy this entire value, including quotes, into your `.env` under the `GITHUB_RSA_PRIVATE_KEY_SOURCE` key;
- in "Advanced" click "Transfer ownership" and transfer it to the organization for which you're setting up the CLA bot (you need to be an admin in the GitHub organization),
- now that you completed the transfer, click "Install" in the "Install app" section. You can either select all repositories or pre-select only a few you want. Either is fine because in the end you control what happens per-repository in the CLA Bot administration Web UI.

If you don't transfer the app into your target organization, it will fail to log administrators in.

## Now start the Docker container and deploy the database:

```
❯ docker run --rm --name cla-bot -it --env-file .env ambv/cla-bot-cpython deployment
```

Note the "deployment" sub-command at the end. This will set up the empty Postgres instance to hold the necessary EdgeDB bits, including schema migrations. This command will finish on its own and exit:

<details>
  <summary>click to see example output</summary>
  
  ```
  Running deployment tasks for a new release...
  edgedb-server --bind-ad…     PID 11 spawned daemon 'edgedb-server --bind-address=127.0.0.1 --emit-server-status=fd://1 --tls-cert-mode=generate_self_signed --backend-dsn=********'
  edgedb-server --bind-ad…  !! INFO 11 2022-02-11T10:47:54.017 edb.server: starting EdgeDB server 1.0-rc.4+c5bc0e8, built on 2022-01-13T01:32Z from revision 9d91f7bbf (2022-01-13T00:01Z) for x86_64-unknown-linux-gnu
  edgedb-server --bind-ad…  !! INFO 11 2022-02-11T10:48:01.177 edb.server: Detected 497 backend connections available.
  edgedb-server --bind-ad…  !! INFO 11 2022-02-11T10:48:04.896 edb.server: Creating the necessary PostgreSQL extensions...
  edgedb-server --bind-ad…  !! INFO 11 2022-02-11T10:48:05.185 edb.server: Initializing the standard library...
  edgedb-server --bind-ad…  !! INFO 11 2022-02-11T10:48:49.463 edb.server: Configuring database: edgedb
  edgedb-server --bind-ad…  !! INFO 11 2022-02-11T10:49:02.243 edb.server: Connection established to backend database: edgedb
  edgedb-server --bind-ad…  !! INFO 11 2022-02-11T10:49:03.759 edb.server: generating self-signed TLS certificate in "/run/edgedb/7bdo.../edbtlscert.pem"
  edgedb-server --bind-ad…  !! INFO 11 2022-02-11T10:49:11.720 edb.server: started 4 compiler worker processes
  edgedb-server --bind-ad…  !! INFO 11 2022-02-11T10:49:11.726 edb.server: Serving on 127.0.0.1:5656
  edgedb-server --bind-ad…  !! INFO 11 2022-02-11T10:49:11.727 edb.server: Serving admin on /run/edgedb/.s.EDGEDB.admin.5656
  edgedb-server --bind-ad…   → READY={"listen_addrs": [["127.0.0.1", 5656]], "port": 5656, "socket_dir": "/run/edgedb", "main_pid": 11, "tenant_id": "V2f1...", "tls_cert_file": "/run/edgedb/7bdo.../edbtlscert.pem", "tls_cert_newly_generated": true}
  edgedb-server --bind-ad…     Initial health check passed.
  edgedb --admin --host=/…     PID 35 running command 'edgedb --admin --host=/var/run/edgedb/.s.EDGEDB.admin.5656'
  edgedb-server --bind-ad…  !! INFO 11 2022-02-11T10:49:53.097 edb.server: Connection established to backend database: edgedb
  edgedb --admin --host=/…  !! OK: ALTER ROLE
  edgedb --admin --host=/…     PID 35 exited with status code 0
  edgedb instance link --…     PID 45 running command 'edgedb instance link --non-interactive --trust-tls-cert --dsn=******** cla'
  edgedb instance link --…  !! Authenticating to edgedb://edgedb@127.0.0.1:5656/edgedb
  edgedb instance link --…  !! Trusting unknown server certificate: SHA1:96ee696dd...
  edgedb instance link --…  !! Successfully linked to remote instance. To connect run:
  edgedb instance link --…  !!   edgedb -I cla
  edgedb instance link --…     PID 45 exited with status code 0
  edgedb -I cla migrate        PID 55 running command 'edgedb -I cla migrate'
  edgedb-server --bind-ad…  !! INFO 11 2022-02-11T10:49:54.435 edb.server: Connection established to backend database: edgedb
  edgedb -I cla migrate     !! Applied m17efft6tcgqio6lxeebecva72z34qh5wdnpvr5fq5vxrueu3fxxza (00001.edgeql)
  edgedb -I cla migrate     !! Applied m1oybewgybopqrrclvjd7yuk2c5wldtkrgh2s7bne72y63hq3joqxq (00002.edgeql)
  edgedb -I cla migrate        PID 55 exited with status code 0
  edgedb-server --bind-ad…     Asking PID 11 to terminate...
  edgedb-server --bind-ad…  !! INFO 11 2022-02-11T10:50:12.005 edb.server: Received signal: Signals.SIGTERM.
  edgedb-server --bind-ad…  !! INFO 11 2022-02-11T10:50:12.006 edb.server: Shutting down.
  edgedb-server --bind-ad…     PID 11 successfully terminated
  ```
</details>

## Now start the Docker container and log into the Web UI

```
❯ docker run --rm --name cla-bot -it -p 5656:5656 -p 3000:3000 --env-file .env ambv/cla-bot-cpython
```

I like to expose both :5656 and :3000 so that I have access to both EdgeDB and to the Web UI. On Heroku only the Web port will be exposed to the Internet.

Now, log in in your browser through your ngrok HTTPS domain, e.g. like `https://cpython-cla.ngrok.io/`. You should see a landing page with a link for Administrator Log-in. This will authenticate you through GitHub only if you are an admin on your GitHub organization. After logging in, this will take you to a dashboard where you can create your initial agreement object:

<img width="963" alt="CLA Bot Admin UI" src="https://user-images.githubusercontent.com/55281/153587670-cf220c5e-8e71-4a8c-9d50-47428ad6dca1.png">

## Create your organization Webhook

At this point you already keep your data in your Heroku PostgreSQL and the Web UI already works with both OAuth and GitHub API integration functional. The last bit we need to set up is a GitHub webhook that will notify CLA bot that new pull request activity is happening on our organization. Again, this will send notifications for all repositories in our org but that's fine because the configuration happens in the CLA Bot Web UI. Repositories that aren't explicitly set up in the Web UI won't trigger any actions.

In your organization account's settings find the "Code, planning, and automation" section with a "Webhooks" page. Click "Add webhook":
- set Payload URL to this path on your ngrok URL, like: `https://cpython-cla.ngrok.io/api/pullrequesthook`
- set "Content type" to application/json,
- set "Secret" to a random string: [some tips on generating good strings for secrets are here](https://docs.github.com/en/developers/webhooks-and-events/webhooks/securing-your-webhooks),
- also save this string in your `.env` file as `SECRET`,
- in "Which events would you like to trigger?", choose "Let me select" and only select "Pull requests",
- Accept the webhook, it should become active right away.
- On your ngrok screen you should see a POST to `/api/pullrequesthook`.

## At this point the CLA bot is functional

You should be able to create pull requests and have the bot interact with them. After confirming that all is functional, it's time to move our bot to Heroku.

## Deployment on Heroku

### Copy all keys and values one by one from your `.env` file to Heroku
The easiest way to do this is using their `heroku config:set` command-line tool. NOTE: change the ngrok `SERVER_URL` to the Heroku one, like: `https://cpython-clabot.herokuapp.com/`.

### Create a new Dyno formation
In the directory with the `.env`, do:
```
❯ heroku git:remote -a cpython-clabot
❯ git push heroku cpython-clabot:main
```

The push command above pushes the `cpython-clabot` branch to `heroku`. This is the branch that contains `heroku.yml` and `Dockerfile.cpython`. The `master` branch in our repo is the upstream cla-bot which wouldn't work.
 
### Go to GitHub settings and switch over ngrok URLs to Heroku URLs
There are fortunately not very many:
- GitHub App "Callback URL"
- GitHub Webhook "Payload URL"

This should be it, your app will now work on Heroku, using the same data as initially set up locally. The dyno will restart in case of trouble, you can scale it up to more than one if you want better responsiveness. Redeploying the app will be as simple as another `git push`.