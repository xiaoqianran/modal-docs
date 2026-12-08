<!-- modal-docs: machine-translated zh-CN from English source -->

# 沙箱安全和隔离

## 安全模型

模态沙箱通过我们提供的两个运行时之一与主机和其他工作负载隔离：

* **gVisor**：[gVisor](https://gvisor.dev/)是Google开发的容器运行时，在用户空间实现Linux系统调用接口。来自沙盒的系统调用由 gVisor 而不是主机内核处理，从而提供比普通容器运行时更​​强的隔离性。
* **虚拟机**：沙盒在自己的 microVM 中运行，具有自己的 Linux 内核，通过 Linux [KVM](https://docs.kernel.org/virt/kvm/index.html) 虚拟机管理程序由 CPU 硬件虚拟化隔离。为需要最强隔离的不受信任代码选择 VM 运行时。

[网络访问控制](/docs/guide/sandbox-networking#outbound-access-control) 适用于两个运行时。

### 工作空间和环境隔离

此外，沙箱无权像模态函数[默认](/docs/guide/restricted-access)那样访问模态工作区中的其他资源。因此，任何恶意代码的传播半径都将仅限于沙箱本身。

## 更多信息
有关我们的[数据保留](/docs/guide/security#data-retention) 和[合规标准](/docs/guide/security#compliance-standards) 的详细信息，请参阅[Modal 的安全和隐私](/docs/guide/security#shared-responsibility-model)。所有沙盒快照和卷数据均静态加密。