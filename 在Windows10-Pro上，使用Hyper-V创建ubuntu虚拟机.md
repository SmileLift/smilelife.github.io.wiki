# 1. 使用Window 10 Pro 自身 Hyper-V 虚拟机。关于Hyper-V 的详细介绍见此网址：
    <br />https://docs.microsoft.com/en-us/virtualization/hyper-v-on-windows/
2. 创建虚拟机时： 
   <br />generation 1 支持64bit 和32bit的guest operating system；
   <br />generation 2 只支持 64bit的guest operating system, 且新创建的Ubuntu虚拟机要去掉“启动安全启动”选项，否则会遇到 UEFI configuration 的问题。
3. 全屏时，屏幕无法全屏:
      <br />https://www.jianshu.com/p/22cffcc4d5b9
  <br />打开：  sudo vim /etc/default/grub
  <br />修改:
    <br />GRUB_CMDLINE_LINUX_DEFAULT="quiet splash" 为 GRUB_CMDLINE_LINUX_DEFAULT="quiet splash video=hyperv_fb:1920x1080"
  <br />刷新: sudo update-grub
   <br />  sudo reboot
