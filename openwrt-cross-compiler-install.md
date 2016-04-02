openwrt cross compiler install

- dev util install : sudo apt-get install subversion build-essential libncurses5-dev zlib1g-dev gawk git ccache gettext libssl-dev xsltproc zip

- get the source : git clone git://git.openwrt.org/14.07/openwrt.git

- prepare build : 
`./scripts/feeds update -a`
`./scripts/feeds install -a`

- configure build : make prereq

- module config : make menuconfig

- run make : 
`make `
`make V=s `
`make V=99`