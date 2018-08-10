Notes to myself:

```
zypper install -y sqlite3-devel
sudo gem install gemstash
```

```
  log "Velum Docker stuff finished at $(date)"
  GEMSTASH=:
  if [[ -x /usr/lib64/ruby/gems/2.5.0/gems/gemstash-1.1.0/exe/gemstash ]]
  then
    GEMSTASH=/usr/lib64/ruby/gems/2.5.0/gems/gemstash-1.1.0/exe/gemstash
    if $GEMSTASH status
    then
            GEMSTASH=:
    else
      log "starting gemstash"
      $GEMSTASH start
    fi
  fi
...
  $GEMSTASH status && { log "stopping gemstash"; {GEMSTASH stop; }
  log "Velum Docker stuff finished at $(date)"
```