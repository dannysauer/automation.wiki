# Bring up a cluster w/ the OIDC code enabled.
1. 

# Bring up the stand-alone dex OIDC Provider (OP)
1. Check out "contained" branch on my dex fork from github.com/dannysauer/dex
   1. git clone git@github.com:dannysauer/dex.git
   1. cd dex
   1. git checkout contained
1. (optional) merge in the upstream dex code from github.com/dex/dex
   1. git remote add upstream git@github.com:coreos/dex.git
   1. git fetch upstream
   1. git rebase upstream/master
1. edit examples/config-dev.yaml
   set the `issuer:` URL to match the DNS host name of your development machine.  Note that this hostname must resolve _via DNS_ from the master and worker nodes running the dex_dex container.  You can check this via:
1. in the root directory of the checkout (where docker-compose.yml is), run `docker up`

# Configure the OIDC provider in vellum
1.