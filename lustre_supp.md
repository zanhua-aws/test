## Issue
If the client can only access a file and its parent using (different) supp groups, reading the file will return a permission denied err.

## Reporducer:
I disabled identiy upcall: `sudo lctl set_param -P mdt.*.identity_upcall=NONE`.
No ACL is configured, only supp groups are set.

```bash
# lustre_perm_test belongs to all groups
[ec2-user@ip-172-31-43-89 ~]$ id lustre_perm_test
uid=3000(lustre_perm_test) gid=3000(lustre_perm_test) groups=3000(lustre_perm_test),3001(perm_grp0),3002(perm_grp1),3003(perm_grp2),3004(perm_grp3),3005(perm_grp4),3006(perm_grp5),3007(perm_grp6),3008(perm_grp7),3009(perm_grp8),3010(perm_grp9),3011(perm_grp10),3012(perm_grp11),3013(perm_grp12),3014(perm_grp13),3015(perm_grp14),3016(perm_grp15),3017(perm_grp16),3018(perm_grp17),3019(perm_grp18),3020(perm_grp19),3021(perm_grp20),3022(perm_grp21),3023(perm_grp22),3024(perm_grp23),3025(perm_grp24),3026(perm_grp25),3027(perm_grp26),3028(perm_grp27),3029(perm_grp28),3030(perm_grp29),3031(perm_grp30),3032(perm_grp31),3033(perm_grp32),3034(perm_grp33),3035(perm_grp34),3036(perm_grp35),3037(perm_grp36),3038(perm_grp37),3039(perm_grp38),3040(perm_grp39),3041(perm_grp40),3042(perm_grp41),3043(perm_grp42),3044(perm_grp43),3045(perm_grp44),3046(perm_grp45),3047(perm_grp46),3048(perm_grp47),3049(perm_grp48),3050(perm_grp49)

# mount point is /fsx
[ec2-user@ip-172-31-43-89 ~]$ sudo mount -t lustre
172.31.10.124@tcp:/fsx on /fsx type lustre (rw,seclabel,checksum,encrypt,flock,lazystatfs,lruresize,nolock,statfs_project,nouser_fid2path,nouser_xattr,verbose)
[ec2-user@ip-172-31-43-89 ~]$ DIR=/fsx

# create files and dir
[ec2-user@ip-172-31-43-89 ~]$ sudo rm -rf $DIR/test_dir && sudo mkdir $DIR/test_dir && echo "random file content" | sudo tee $DIR/test_dir/file > /dev/null

# setup permissions and owners. The user (lustre_perm_test), in theorey, can access the file and it's parent dir using different supp group.
[ec2-user@ip-172-31-43-89 ~]$ sudo chmod 777 $DIR && sudo chmod 770 $DIR/test_dir && sudo chmod 640 $DIR/test_dir/file
[ec2-user@ip-172-31-43-89 ~]$ sudo chown 0:0 $DIR/test_dir && sudo chown 0:3032 $DIR/test_dir && sudo chown 0:3047 $DIR/test_dir/file

# drop cache
[ec2-user@ip-172-31-43-89 ~]$ echo 3 | sudo tee /proc/sys/vm/drop_caches > /dev/null
[ec2-user@ip-172-31-43-89 ~]$ sudo lctl dk > ~/temp

# cat the file; permission denied
[ec2-user@ip-172-31-43-89 ~]$ sudo su - lustre_perm_test -c "cat $DIR/test_dir/file"
cat: /fsx/test_dir/file: Permission denied
[ec2-user@ip-172-31-43-89 ~]$ sudo lctl dk > ~/temp

# dk output, (previously I set: lctl set_param debug=sec)
# Server hints 3032, the gid of $DIR/test_dir. If server hints 3047, we won't get denied.
[ec2-user@ip-172-31-43-89 ~]$ cat ~/temp
00000002:08000000:12.0F:1773952298.846474:0:137331:0:(mdc_locks.c:677:mdc_intent_getattr_pack()) packed 'test_dir' as security xattr name
00000080:08000000:12.0:1773952298.847534:0:137331:0:(namei.c:750:ll_lookup_it_finish()) server returned security context for [0x200000401:0x46:0x0]
00000002:08000000:12.0:1773952298.848556:0:137331:0:(mdc_locks.c:368:mdc_intent_open_pack()) packed 'file' as security xattr name
00000080:08000000:12.0:1773952298.849580:0:137331:0:(namei.c:945:new_suppgid_from_req()) new suppgid from body: 3032
Debug log: 4 lines, 4 kept, 0 dropped, 0 bad.
```
