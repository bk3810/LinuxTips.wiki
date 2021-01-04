# 웹 업데이트 방법
개발PC에서 빌드 후 
Device에서 NFS로 설정된 dist/를 마운트하고 파일들을 복사한다.

### update_www ##########################################################################
mkdir -p /tmp/dist

mount -o nolock 192.168.40.233:/home/bkkim/mnt/git/gen3/nexx360-settings/dist /tmp/dist

rm -r /var/www/_nuxt
cp -a /tmp/dist/* /var/www/

umount /tmp/dist
#######################################################################################


# md5sum vs sha1sum 속도테스트 in Device
 md5sum > sha1sum 3배정도 차이남.

# Get file using tftp
tftp -g -r P2PTunnelServer 192.168.40.233
