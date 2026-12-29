1. Kali 和 Ubuntu 互通检查，每次手动 ping/curl，能不能自动化？
Host-Only 是什么：VirtualBox 的一种虚拟网卡模式，只让宿主机和虚拟机、虚拟机之间通信，不走外网。
2. 怎么让 Kali 和 Ubuntu 通信：两台机挂同一张 Host-Only 网卡，在同一个 192.168.56.x 网段，直接 ping / curl 互通。
3. 解决什么问题：让攻击机和靶机隔离互通，不经过外网，不碰外部目标。
