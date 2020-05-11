

#### 1. Install the PF_RING kernel Module

```sh
cd PF_RING/kernel
make
sudo make install
```

#### 2. Run PF_RING

See the [docs](https://www.ntop.org/guides/pf_ring/get_started/git_installation.html#running-pf-ring)
for more options.

```sh
# sudo insmod ./pf_ring.ko [min_num_slots=N] [enable_tx_capture=1|0] [ enable_ip_defrag=1|0]
sudo insmod pf_ring.ko min_num_slots=65536
```

**min_num_slots**
    Minimum number of packets the kernel module should be able to enqueue (default – 4096).

#### 3. Compile and run Zero Copy (ZC) drivers

```sh
# Determine the driver family
ethtool -i eth1 | grep driver
> e1000e

# Compile and load the corresponding driver
cd PF_RING/drivers/intel
make
cd e1000e/e1000e-*-zc/src
sudo ./load_driver.sh
```

#### 4. Compile libpcap and libpfring 

```sh
cd PF_RING/userland/lib
./configure && make
sudo make install
cd ../libpcap
./configure && make
sudo make install
```

#### 5. Run Zero Copy Load Balancer

Start the ZC load balancer establishing cluster and queues to interface with.

See the [docs](https://www.ntop.org/guides/pf_ring/rss.html?highlight=zbalance_ipc#zc-load-balancing-zbalance-ipc)
for more options

```sh
cd PF_R/userland/examples_zc
# sudo zbalance_ipc -i zc:eth1 -n $CORES -c $CLUSTER_NUM -g 1
sudo ./zbalance_ipc -i zc:eth1 -n 2 -c 10 -g 1 -m 1

# comma separate when load balancing from more than one interface
sudo ./zbalance_ipc -i zc:eth1,zc:eth0 -n 2 -c 10 -g 1 -m 1
```

**-g** is the core affinity for the capture/distribution thread

**-c** declares the ZC cluster ID

**-n** specifies the number of egress queues

**-m** selects the hash function (there are a few options available, or it is possible to write a custom one)

    0: Round-Robin (default)
    1: IP hash
    ...

**NOTE:** If listening on more than one interface with zbalance_ipc they MUST be comma separated. Using other methods can lead to transparent failure and packet loss.

See [PF_RING Documentation](https://www.ntop.org/guides/pf_ring) for the latest
information on how to run PF_RING ZC correctly.

