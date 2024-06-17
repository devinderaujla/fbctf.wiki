To install:
Create a VM with Ubuntu 16 as required by this app
I created it with 8vCPU and 8GB ram and exposed VT-d and cpu counters (esxi 7)
git clone <githum repo>
cd fbctf
./extra/provision.sh -m prod -s $PWD
Navigate to the ip address of the vm
