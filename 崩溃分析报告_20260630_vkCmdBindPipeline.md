
# Crash 分析报告：VK_ERROR_DEVICE_LOST + vkCmdBindPipeline

## 崩溃关键信息

| 项目 | 内容 |
|------|------|
| **设备** | OnePlus LE2110 (一加9 Pro)，SM8350 (骁龙888)，Adreno 660 |
| **系统** | Android 14 |
| **引擎** | UE 5.5.4 Development |
| **编译时间** | Jun 29 2026 10:56:32 |
| **崩溃时间** | 2026.06.30-12.01.09 (运行约3分钟) |
| **启动参数** | `-dpcvars=r.Vulkan.UseChunkedPSOCache=0 -ExecCmds="r.asyncpso.enable 0,r.PSOPrecaching 0"` |

## 崩溃调用栈

```
#00 pc 00000000001716f4 /vendor/lib64/hw/vulkan.adreno.so (qglinternal::vkCmdBindPipeline(VkCommandBuffer_T*, VkPipelineBindPoint, VkPipeline_T*)+4)
#01 pc 000000002a0ee234 libUnreal.so FVulkanCommandListContext::RHISetGraphicsPipelineState (VulkanPipelineState.cpp:571)
    [Inline] FVulkanPendingGfxState::Bind(VkCommandBuffer_T*) (VulkanPendingState.h:278)
    [Inline] FVulkanRHIGraphicsPipelineState::Bind(VkCommandBuffer_T*) (VulkanPipeline.h:724)
    [Inline] VulkanRHI::vkCmdBindPipeline(VkCommandBuffer_T*, VkPipelineBindPoint, VkPipeline_T*) (VulkanCommandWrappers.h:1037:3)
#02 pc 00000000198093d8 libUnreal.so FRHICommand<FRHICommandSetGraphicsPipelineState>::ExecuteAndDestruct (RHICommandList.h:1572:12)
#03 pc 0000000019852234 libUnreal.so FRHICommandListBase::Execute() (RHICommandList.cpp:793:8)
#04 pc 000000001985586c libUnreal.so FRHICommandListExecutor::FTranslateState::Translate (RHICommandList.cpp:1321:11)
#05 pc 00000000198a3708 libUnreal.so FRHICommandListExecutor::FSubmitState::Dispatch (RHICommandList.cpp:1282:19)
#06 pc 00000000198535ac libUnreal.so FRHICommandListExecutor::FTaskPipe::Execute (RHICommandList.cpp:1004)
#07 pc 0000000017b48f18 libUnreal.so TGraphTask<TFunctionGraphTaskImpl>::ExecuteTask() (TaskGraphInterfaces.h:652)
#08 pc 0000000017368acc libUnreal.so UE::Tasks::Private::FTaskBase::TryExecuteTask() (TaskPrivate.h:505:6)
#09 pc 0000000017375a10 libUnreal.so FNamedTaskThread::ProcessTasksNamedThread (TaskGraph.cpp:781)
#10 pc 00000000173744bc libUnreal.so FNamedTaskThread::ProcessTasksUntilQuit (TaskGraph.cpp:669:4)
#11 pc 0000000019a9148c libUnreal.so FRHIThread::Run() (RenderingThread.cpp:270:32)
#12 pc 00000000175cb7fc libUnreal.so FRunnableThreadPThread::Run() (PThreadRunnableThread.cpp:25:24)
#13 pc 000000001736dff0 libUnreal.so FRunnableThreadPThread::_ThreadProc(void*) (PThreadRunnableThread.h:187:15)
#14 pc 0000000000082d74 /apex/com.android.runtime/lib64/bionic/libc.so
#15 pc 00000000000751f0 /apex/com.android.runtime/lib64/bionic/libc.so
```

## 日志中的关键错误

**最后一条日志：**

```
LogVulkanRHI: Error: VulkanRHI::vkQueueSubmit(Queue, 1, &SubmitInfo, Fence->GetHandle()) failed, VkResult=-4
 at ./Runtime/VulkanRHI/Private/VulkanQueue.cpp:74 
 with error VK_ERROR_DEVICE_LOST

LogAndroid: FAndroidMisc::RequestExit(1, VerifyVulkanResult)
```

**崩溃前的 Shader 阻塞警告：**

```
LogShaderLibrary: Warning: Spent 2.21 ms in a blocking wait for shader preload, NumRefs: 1, FramePreloadStarted: 3678, CurrentFrame: 3678
```

## 崩溃时序分析

崩溃发生在 Loading 界面关闭后的首帧渲染阶段：

1. **Frame 686** — Loading 界面关闭，大量 UI Widget 销毁（WBP_Loading3、WBP_Loading_SpeakingList 等）
2. **Frame 691** — 大量新 UI Widget 重建（InputHintPanel、BP_InputKeyHintImage 等）
3. **Frame 700-707** — 大量世界 Actor 流入（Niagara 组件、HouseActor、Door 等）
4. **崩溃** — RHI 线程执行 `vkCmdBindPipeline` 时 Pipeline handle 无效，`vkQueueSubmit` 返回 `VK_ERROR_DEVICE_LOST`

## 根因分析

### 直接原因：VK_ERROR_DEVICE_LOST

GPU 设备丢失，Adreno 660 驱动报告设备不可用。调用栈中 `vkCmdBindPipeline` 传入了无效的 Pipeline handle。

### 根本原因

**1. 场景加载后首帧渲染压力过大导致 GPU 超时（TDR）**

Loading 界面关闭后，短时间内产生了大量新的渲染状态和 Pipeline 需求：
- 大量 UI Widget 重建
- 大量世界 Actor 流入
- 大量新材质需要渲染

**2. 同步 PSO 编译 + Shader 预加载阻塞**

启动参数中明确禁用了异步 PSO：
```
r.asyncpso.enable 0
r.PSOPrecaching 0
r.Vulkan.UseChunkedPSOCache=0
```

所有 Pipeline 编译都是同步阻塞的。当大量新材质需要渲染时，RHI 线程在等待 PSO 编译完成的过程中，GPU 侧因为长时间无响应触发了 TDR（Timeout Detection and Recovery）。

**3. Adreno 660 驱动问题**

骁龙888 的 Adreno 660 是已知存在 Vulkan 驱动稳定性问题的 GPU，特别是在以下场景：
- 大量 Pipeline 快速创建/切换
- Command Buffer 中包含无效或已过期的资源引用
- GPU 负载突然飙升时的 TDR 超时

## 修复建议

### 短期修复

1. **开启异步 PSO 编译** — 移除 `r.asyncpso.enable 0` 参数，允许 PSO 异步编译，避免 RHI 线程阻塞：
   ```
   r.asyncpso.enable 1
   r.PSOPrecaching 1
   ```

2. **在 `vkQueueSubmit` 返回 `VK_ERROR_DEVICE_LOST` 后添加优雅降级** — 避免继续提交命令导致二次崩溃。

### 中期修复

3. **PSO 预热** — 在 Loading 阶段预编译即将使用的 PSO，减少首帧渲染时的 Pipeline 创建压力。

4. **分帧加载** — 将 Actor 流入和 UI 重建分散到多帧执行，避免单帧渲染压力过大。

### 长期修复

5. **针对 Adreno 660 设备降低画质档位** — 减少同时活跃的 Pipeline 数量和 GPU 负载。

6. **添加 Device Lost 恢复机制** — 检测到 `VK_ERROR_DEVICE_LOST` 后尝试重建 Vulkan 设备或优雅退出并提示用户。

## 结论

| 项目 | 内容 |
|------|------|
| **崩溃类型** | GPU Device Lost → SIGSEGV |
| **崩溃线程** | RHI Thread |
| **直接原因** | `vkQueueSubmit` 返回 `VK_ERROR_DEVICE_LOST`（GPU TDR超时） |
| **根本原因** | Loading 结束后首帧渲染压力过大（大量UI重建 + Actor流入 + 同步PSO编译），导致 Adreno 660 GPU 超时 |
| **关键因素** | 启动参数禁用了异步PSO（`r.asyncpso.enable 0`），所有 Pipeline 编译都是同步阻塞的 |
| **设备相关性** | 骁龙888 Adreno 660 已知存在 TDR 敏感性问题 |
