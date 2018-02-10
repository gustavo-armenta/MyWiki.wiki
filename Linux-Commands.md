### Host information
```
# Get host name
hostname

# Get host ip addresses
hostname -i

# Get DNS servers
cat /etc/resolv.conf 

# Get current time
date

# Disk space
df -h

# Memory usage
cat /proc/meminfo

# Kernel version
cat /proc/version

# OS distribution version
lsb_release -a
```

### Search file contents
```
# return file and line number
grep -isnIr "expression" *

# return file
grep -ilsIr "expression" *
```

### Web Request
```
# response body
curl http://www.google.com

# response headers
curl -sIX GET http://www.google.com

# submit POST with headers and body
curl \
 -H "Accept: application/json" \
 -H "Content-type: application/json" \
 -X POST \
 -d '{"id":100}' \
 http://www.google.com
```

### User Management
```
# list users
cut -d: -f1 /etc/passwd

# add user
sudo useradd username
sudo passwd username

# list groups
cut -d: -f1 /etc/group

# add user to sudo group
sudo usermod -aG sudo username
su - username
sudo ls -la /root

# remove user from sudo group
sudo usermod -R sudo username
```

### Firewall
```
# enable firewall
sudo ufw enable

# list firewall rules
sudo ufw status verbose

# open port
sudo ufw allow http
sudo ufw allow 80/tcp
sudo ufw allow 6000:6007/tcp
sudo ufw allow from 15.15.15.0/24 to any port 22

#delete rule
sudo ufw delete allow http
```