# Bring up a cluster w/ the OIDC code enabled.
1. Set up dev environment (which you've probably already done)
   ```
   git clone git@github.com:kubic-project/automation
   cd automation
   ./caasp-devenv --setup
   ```
1. check out oidc-aware velum
   ```
   cd ../velum
   git remote add dannysauer git@github.com:dannysauer/velum
   git fetch dannysauer
   git checkout dannysauer/oidc_support_3
   ```
1. check out oidc-aware salt
   ```
   cd ../salt
   git remote add dannysauer git@github.com:dannysauer/salt
   git fetch dannysauer
   git checkout dannysauer/oidc_support
   #git remote add nanoscopic git@github.com:nanoscopic/salt
   #git fetch nanoscopic
   #git checkout nanoscopic/oidc
   ```
1. `cd ../automation && ./caasp-devenv --build` (with whatever other options, like `-L provo`)
1. ssh admin and add MySQL table (until table is automated with bootstrap)
   * I use `admin_mysql` from my .bashrc, which is essentially David's function.  However it happens, get to a mysql prompt on the admin node and paste this:
     ```
     CREATE TABLE `dex_connectors_oidc` (
       `id` int(2) auto_increment PRIMARY KEY,
       `created_at` datetime,
       `updated_at` datetime,
       `name` varchar(255),
       `provider_url` varchar(255),
       `client_id` varchar(255),
       `client_secret` varchar(255),
       `callback_url` varchar(2048) DEFAULT 'http://127.0.0.1:5556/callback',
       `basic_auth` boolean DEFAULT 1 NOT NULL);
     ```

1. `./caasp-devenv --bootstrap` or manually bootstrap

# Bring up the stand-alone dex OIDC Provider (OP)
1. Check out "contained" branch on the dex fork at github.com/dannysauer/dex
   ```
   git clone git@github.com:dannysauer/dex.git
   cd dex
   git checkout contained
   ```
1. (optional) merge in the upstream dex code from github.com/dex/dex in the very unlikely event that there's been an important change which affects the example config file.
   ```
   git remote add upstream git@github.com:coreos/dex.git
   git fetch upstream
   git rebase upstream/master
   ```
1. edit examples/config-dev.yaml
   * set the `issuer:` URL to match the DNS host name of your development machine.  Note that this hostname must resolve _via DNS_ from the master and worker nodes running the dex_dex container.  You can check this via: `docker exec _container_id_ ping -c 1 _host_name_`.  You should get a response back, and it should show the IP address of the host.  The URL used as the issuer _must_ be exactly the URL you use in the OIDC provider URL field in Vellum"
   * If you do not have a DNS-resolvable name, you can set up dnsmasq to provide DNs services.  It's already installed, so trivial to configure.  If you already have the FQDN in /etc/hosts, all you should need to do is start dnsmasq.  It'll read /etc/hosts and create DNS entries from that.  Then just point /etc/resolv.conf at 127.0.0.1 and you're set.  There are various other ways to do this, including creating a file in /etc/dnsmasq.d with 'address=/my.host.com/192.168.1.1' or starting dnsmasq with the `--address=` argument formatted exactly the same way (`/host/ip`).  There are also other solutions online.  A full explanation is out of scope for this document.
1. in the root directory of the checkout (where docker-compose.yml is), run `docker-compose up`
   * it might be good to do this in screen or tmux or similar; you'll want to leave this running for testing
   * output should look roughly like this:
   ```
   sauer@lightning:~/dev/dex$ docker-compose up
   Creating network "dex_default" with the default driver
   Pulling base (quay.io/coreos/dex:v2.10.0)...
   v2.10.0: Pulling from coreos/dex
   b7f33cc0b48e: Pull complete
   96c6683a1922: Pull complete
   33da7a543060: Pull complete
   173c3af97bf2: Pull complete
   Digest: sha256:218f898d8f0cbbb190c76404bb13d599ac64c64384a999472e2278ed4e34496f
   Status: Downloaded newer image for quay.io/coreos/dex:v2.10.0
   Creating dex_base_1 ... done
   Creating dex_dex_1  ... done
   Attaching to dex_base_1, dex_dex_1
   base_1  | dex Version: v2.10.0
   base_1  | Go Version: go1.9.2
   base_1  | Go OS/ARCH: linux amd64
   dex_1   | time="2018-08-24T18:45:28Z" level=info msg="config using log level: debug"
   dex_1   | time="2018-08-24T18:45:28Z" level=info msg="config issuer: http://lightning.home.dannysauer.com:5556/dex"
   dex_1   | time="2018-08-24T18:45:28Z" level=info msg="config storage: sqlite3"
   dex_1   | time="2018-08-24T18:45:28Z" level=info msg="config static client: example-app"
   dex_1   | time="2018-08-24T18:45:28Z" level=info msg="config connector: mock"
   dex_1   | time="2018-08-24T18:45:28Z" level=info msg="config connector: local passwords enabled"
   dex_1   | time="2018-08-24T18:45:28Z" level=info msg="config response types accepted: [code]"
   dex_1   | time="2018-08-24T18:45:28Z" level=info msg="config skipping approval screen"
   dex_1   | time="2018-08-24T18:45:28Z" level=info msg="listening (http/telemetry) on 0.0.0.0:5558"
   dex_1   | time="2018-08-24T18:45:28Z" level=info msg="listening (http) on 0.0.0.0:5556"
   dex_base_1 exited with code 0
   ```

# Configure and test the OIDC provider in velum
1. log in to admin.devenv.caasp.suse.net
1. under settings, click `new oidc provider`
1. fill in the values
   * name is arbitrary (will be the string the user generally sees)
   * Endpoint URL is the is the same as the issuer from the config file
   * callback URL should be Kubernetes callback URL: `https://kube-api-x1.devenv.caasp.suse.net:32000/callback` (in config file's static client list)
   * leave basic auth on (turning it off is for rare non-compliant OPs)
   * client id is `example-app` (from the static clients in config file)
   * client secret is `ZXhhbXBsZS1hcHAtc2VjcmV0` (from the static clients in config file)
1. save and apply changes
1. wait for orchestration to complete
1. Go to https://admin.devenv.caasp.suse.net/oidc/
1. Select the "Log in with X" button which matches the name you provided in the setup
1. Select either option
   * Log in with email: use the email and password from the example config (defaults are admin@example.com/password)
   * Log in with Example: use the "mock" provider in dex, which doesn't prompt for anything, just returns success
1. You should be redirected to Velum and be presented with a kubeconfig for the user you selected in the previous step
1. You should also see a log message in the dex window; success with the mock option looks like this:
   `dex_1   | time="2018-08-24T19:15:15Z" level=info msg="login successful: connector \"mock\", username=\"Kilgore Trout\", email=\"kilgore@kilgore.trout\", groups=[\"authors\"]"`

# clean up testing environment
1. `./caasp-devenv --destroy`
