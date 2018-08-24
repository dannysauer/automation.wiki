# Bring up a cluster w/ the OIDC code enabled.

# Bring up the stand-alone dex OIDC Provider (OP)
1. Check out "contained" branch on my dex fork
1. edit examples/config-dev.yaml
   set the `issuer:` URL to match the DNS host name of your development machine.  Note that this hostname must resolve _via DNS_ from the master and worker nodes running the dex_dex container.  You can check this via: