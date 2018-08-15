So, re: reverting to a known-good state...  Why not use virsh snapshots?  I'd think you could create live snapshots once it's up and running:
```sauer@lightning:~/kubic.local> for D in $(sudo virsh list --name)
do
  sudo virsh shutdown $D && watch -egn 1 sudo virsh domstate $D
  sudo virsh snapshot-create-as --domain $D --name "baseline" --description "baseline snapshot" --atomic
done
Domain snapshot baseline created
Domain snapshot baseline created
Domain snapshot baseline created
Domain snapshot baseline created
```
...Then break whatever, and restore the baseline snapshots, right?
```sauer@lightning:~/kubic.local> for D in $(sudo virsh list --name --all)
do
  sudo virsh shutdown $D && watch -egn 1 sudo virsh domstate $D
  sudo virsh snapshot-revert $D baseline
  sudo virsh start $D
done
```