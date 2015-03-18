# Compiling our OpenWRT fork

In order to get it up and running you basically have to do this:

```
cd DeveloperFolder
git clone git://github.com/babelbee/openwrt.git
cd openwrt
./scripts/feeds update
./scripts/feeds install -a
cp babelbee_config .config
make oldconfig
make
```

After a long compilation period the results will be in `openwrt/bin/brcm2708/`.