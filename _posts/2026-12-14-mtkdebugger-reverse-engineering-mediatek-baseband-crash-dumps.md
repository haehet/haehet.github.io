---
title: "MTKdebugger: MediaTek Baseband Crash Dump Debugger"
date: 2026-12-14 12:00:00 +0900
categories: [Baseband]
tags: [mediatek, reverse-engineering]
description: An analysis of MediaTek baseband crash dump mechanisms and the proprietary MUXZ file format, introducing MTKdebugger to reconstruct CPU registers and memory without rooting the device.
image:
  path: /assets/img/posts/mtkdebugger/cover.png
  alt: MTKdebugger logo
toc: true
---

MTKdebugger is a debugger designed to reconstruct and analyze memory and CPU register states from MediaTek baseband crash dumps.

In this article, I reverse engineer the **MediaTek MT6855 baseband firmware** to examine its exception handling mechanism and crash dump generation process. I also reverse engineer `emdlogger`, an AP-side component responsible for collecting and storing modem dump data, to analyze the MUXZ file format and its compression scheme. Based on these findings, I explain how MTKdebugger works.

## 1. Introduction 

The baseband is the modem subsystem responsible for transmitting and receiving cellular signals and processing communication protocols in a smartphone. As cellular technologies evolve, baseband firmware continues to grow in size and complexity, making baseband security research increasingly important.

However, baseband firmware is closed source, and the application processor (AP) and communication processor (CP) are separate. These characteristics make baseband analysis considerably more challenging than conventional software analysis.

While conducting vulnerability research on the MediaTek baseband, I encountered the limitations of the available debugging environment firsthand. When validating the vulnerabilities I had identified, the baseband crash logs accessible without root privileges provided only limited information, as shown below:

```
(MCU_core1,vpe0,tc0(VPE3))
[Fatal error(ADDRESS_ERROR_LOAD)] err_code1:0x00000004 err_code2:0x61616161 err_code3:0x61616161

ELM r/wlat:PASS
```

The difficulty of inspecting register values and memory states made baseband firmware analysis particularly inconvenient. Furthermore, rooting the Xiaomi device used in this research required unlocking its bootloader. At the time, I was also required to wait at least 30 days after creating a Xiaomi account, which further complicated the analysis.

This motivated me to develop a dump debugger capable of analyzing baseband crash dumps without requiring root access.

## 2. Background 

This section introduces MTK Logger, the tool responsible for collecting dump files, and discusses its file format.

### 2.1 MTK Logger

MTK Logger is a diagnostic and logging tool used on Android devices equipped with MediaTek chipsets to record system activity and investigate the causes of failures. In addition to conventional Android system logs, MTK Logger can collect logs related to internal baseband activity.

![MTK Logger](/assets/img/posts/mtkdebugger/mtk-logger.png)

On commercial Android devices, MTK Logger is often not visible in the standard application list. However, it can be accessed through MediaTek’s Engineer Mode.

On some Android devices equipped with MediaTek chipsets, Engineer Mode can be accessed by entering the following code in the phone application:

`*#*#3646633#*#*`

The logging tool can then be accessed by selecting **DebugLoggerUI** under the **Log and Debugging** tab.

### 2.2. MediaTek Proprietary Log Format and ELT

Modem logs collected by MTK Logger are stored in MediaTek’s proprietary binary file format rather than as plain text.

MediaTek provides dedicated analysis tools, such as Catcher and ELT (Evolved Logging Tool), for processing this data. ELT decodes modem logs to display internal baseband trace messages, protocol messages, and information related to failures.

However, these tools are not readily accessible to independent security researchers through official channels.



## 3. Exception Handling

In this section, I trace the exception handling flow in the MediaTek baseband and examine how the CPU register state at the time of an exception is saved in memory.

### 3.1 **Exception Vector**

In the nanoMIPS architecture, when an exception occurs, the CPU interrupts its current execution flow and branches to exception handling code. Under normal operating conditions (`Status.BEV = 0`), the address of the exception vector is determined by adding an exception-specific offset to the base address configured in the EBase (Exception Base) register, one of the CP0 registers.

Most general exceptions are handled through the general exception vector located at `EBase + 0x180`. The exception handler then examines registers such as the CP0 Cause register to identify the cause of the exception and handle it accordingly.

In the baseband firmware under analysis, the exception vector base address is set to `0x90004000`. The general exception vector is therefore located at `0x90004180`. Its decompiled code is shown below:

```c
void general_ex_vector(void)

{
  uint in_k0;
  uint in_k1;
  
  C0.KScratch1 = C0.KScratch1 & 0xffffffff00000000 | (ulonglong)in_k0;
  C0.KScratch2 = C0.KScratch2 & 0xffffffff00000000 | (ulonglong)in_k1;
  C0.KScratch5 = C0.KScratch5 & 0xffffffff00000000 | C0.TCSchedule & 0xffffffff;
  C0.TCSchedule = C0.TCSchedule & 0xffffffff00000000 | 0xc;
  _DAT_a0291c00 = &DAT_00002222;
  *(undefined4 *)(&DAT_28b48514 + ((C0.EBase & 0x3ff) - ((C0.EBase & 0x3ff) >> 2)) * 4) = 3;
  general_ex_handler();
  return;
}
```

The exception vector performs several initial operations before calling `general_ex_handler`, the common entry point for exceptions other than IRQs.
### 3.2. Exception Context Saving

```c
void general_ex_handler(undefined4 param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4,
                       undefined4 param_5,undefined4 param_6,undefined4 param_7,undefined4 param_8)

{
  undefined4 in_at;
  undefined4 in_t4;
  undefined4 in_t5;
  undefined4 in_t0;
  undefined4 in_t1;
  undefined4 in_t2;
  undefined4 in_t3;
  undefined4 unaff_s0;
  undefined4 unaff_s1;
  undefined4 unaff_s2;
  undefined4 unaff_s3;
  undefined4 unaff_s4;
  undefined4 unaff_s5;
  undefined4 unaff_s6;
  undefined4 unaff_s7;
  undefined4 in_t8;
  undefined4 in_t9;
  int iVar1;
  undefined4 in_gp;
  undefined4 in_fp;
  undefined4 unaff_retaddr;
  
  iVar1 = (((C0.EBase & 0x3ff) - ((C0.EBase & 0x3ff) >> 2)) + 1) * 0x2000;
  *(undefined4 *)(&DAT_28b484a4 + iVar1) = 0;
  *(undefined4 *)(&DAT_28b484a8 + iVar1) = in_at;
  *(undefined4 *)(&DAT_28b484ac + iVar1) = in_t4;
  *(undefined4 *)(&DAT_28b484b0 + iVar1) = in_t5;
  *(undefined4 *)(&DAT_28b484b4 + iVar1) = param_1;
  *(undefined4 *)(&DAT_28b484b8 + iVar1) = param_2;
  *(undefined4 *)(&DAT_28b484bc + iVar1) = param_3;
  *(undefined4 *)(&DAT_28b484c0 + iVar1) = param_4;
  *(undefined4 *)(&DAT_28b484c4 + iVar1) = param_5;
  *(undefined4 *)(&DAT_28b484c8 + iVar1) = param_6;
  *(undefined4 *)(&DAT_28b484cc + iVar1) = param_7;
  *(undefined4 *)(&DAT_28b484d0 + iVar1) = param_8;
  *(undefined4 *)(&DAT_28b484d4 + iVar1) = in_t0;
  *(undefined4 *)(&DAT_28b484d8 + iVar1) = in_t1;
  *(undefined4 *)(&DAT_28b484dc + iVar1) = in_t2;
  *(undefined4 *)(&DAT_28b484e0 + iVar1) = in_t3;
  *(undefined4 *)(&DAT_28b484e4 + iVar1) = unaff_s0;
  *(undefined4 *)(&DAT_28b484e8 + iVar1) = unaff_s1;
  *(undefined4 *)(&DAT_28b484ec + iVar1) = unaff_s2;
  *(undefined4 *)(&DAT_28b484f0 + iVar1) = unaff_s3;
  *(undefined4 *)(&DAT_28b484f4 + iVar1) = unaff_s4;
  *(undefined4 *)(&DAT_28b484f8 + iVar1) = unaff_s5;
  *(undefined4 *)(&DAT_28b484fc + iVar1) = unaff_s6;
  *(undefined4 *)(&DAT_28b48500 + iVar1) = unaff_s7;
  *(undefined4 *)(&DAT_28b48504 + iVar1) = in_t8;
  *(undefined4 *)(&DAT_28b48508 + iVar1) = in_t9;
  *(int *)(&DAT_28b4850c + iVar1) = iVar1 + 0x28b48560;
  *(BADSPACEBASE **)(&DAT_28b48510 + iVar1) = register0x00000074;
  *(undefined4 *)(&DAT_28b48514 + iVar1) = in_gp;
  *(undefined4 *)(&DAT_28b4851c + iVar1) = in_fp;
  *(undefined4 *)(&DAT_28b48520 + iVar1) = unaff_retaddr;
  *(undefined4 *)(&DAT_28b48524 + iVar1) = 0;
  *(undefined4 *)(&DAT_28b48528 + iVar1) = 0;
  *(undefined4 *)(&DAT_28b4852c + iVar1) = C0.Status;
  *(undefined4 *)(&DAT_28b48530 + iVar1) = C0.Cause;
  *(undefined4 *)(&DAT_28b48534 + iVar1) = C0.EPC;
  *(undefined4 *)(&DAT_28b48538 + iVar1) = C0.ErrorEPC;
  *(undefined4 *)(&DAT_28b4853c + iVar1) = C0.BadVAddr;
  *(undefined4 *)(&DAT_28b48540 + iVar1) = C0.Count;
  *(undefined4 *)(&DAT_28b48544 + iVar1) = C0.VPEControl;
  *(undefined4 *)(&DAT_28b48548 + iVar1) = C0.Context;
  *(undefined4 *)(&DAT_28b4854c + iVar1) = C0.ContextConfig;
  *(undefined4 *)(&DAT_28b48550 + iVar1) = C0.EntryHi;
  *(undefined4 *)(&DAT_28b48554 + iVar1) = C0.ErrCtl;
  *(undefined4 *)(&DAT_28b48558 + iVar1) = C0.BadInstr;
  *(undefined4 *)(&DAT_28b4855c + iVar1) = C0.BadInstrX;
  *(BADSPACEBASE **)(&DAT_28b48518 + iVar1) = register0x00000074;
  *(undefined4 *)(&DAT_28b4850c + iVar1) = C0.KScratch1;
  *(undefined4 *)(&DAT_28b48510 + iVar1) = C0.KScratch2;
  stack_system_error(&DAT_28b484a4 + iVar1);
  return;
}
```
`general_ex_handler` saves the register state at the time of the exception to a designated memory location and then calls `stack_system_error`.
### 3.3 Exception Context Backup
`stack_system_error` internally calls `exception_enter_setup`.

```c
void stack_system_error(ex_reg_frame *frame)

{
  undefined4 *puVar1;
  int iVar2;
  undefined4 uVar3;
  int iVar4;
  int iVar5;
  undefined *puVar6;
  uint uVar7;
  uint uVar8;
  
  iVar2 = C0.TraceDBPC;
  if (C0.KScratch3 == 0) {
    uVar3 = MDCIRQ_EX_WD_Triggered_NMI(C0.TraceDBPC);
    *(undefined4 *)(iVar2 * 4 + 0x263b5af8) = uVar3;
  }
  if ((frame->status >> 0x13 & 1) != 0) {
    frame->status = frame->status & 0xfffffffd | 0x400004;
  }
  exception_enter_setup(frame);
  if (_DAT_24a8d02c == ((ushort)C0.EBase & 0x3ff) >> 2) goto LAB_90b80552;
  iVar4 = kal_atomic_update_return(&DAT_28b48548,1,0xffffffff);
  if (iVar4 != 0) goto LAB_90b80532;
  ex_set_step_logging(0x300);
  _DAT_24a8d020 = iVar2;
  uVar3 = 4;
  while( true ) {
    while( true ) {
      while( true ) {
        exception_handler(uVar3);
LAB_90b80532:
        iVar4 = kal_atomic_update_return(&DAT_28b48544,1,0xffffffff);
        if (iVar4 != 0) break;
        ex_set_step_logging(0x400);
        _DAT_24a8d01c = iVar2;
        uVar3 = 5;
      }
LAB_90b80552:
      if (iVar2 == _DAT_24a8d028) break;
      ex_set_step_logging(0x450);
      uVar3 = 6;
    }
    ex_set_step_logging(0x16);
    puVar1 = _DAT_24a31f1c;
    if ((frame->status >> 2 & 1) == 0) {
      uVar8 = 0xffffffff;
      if ((frame->status >> 1 & 1) != 0) {
        uVar8 = frame->epc;
      }
    }
    else {
      uVar8 = frame->error_epc;
    }
    _DAT_24a31f1c[3] = uVar8;
    puVar1[4] = frame;
    if (C0.KScratch3 == 1) {
      ex_set_step_logging(0x17);
      uVar8 = _DAT_24a31f1c[3];
      if (uVar8 == 0) {
        uVar8 = frame->ra;
      }
      iVar4 = 0;
      do {
        iVar5 = drv_cache_read_l1_icache_line(uVar8,iVar4 + 0x403dd34);
        if (iVar5 != 0) {
          *(uint *)(iVar4 + 0x403dd30) = uVar8 & 0xffffffe0;
        }
        iVar4 = iVar4 + -0x24;
        uVar8 = uVar8 - 0x20;
      } while (iVar4 != -0x90);
      iVar4 = 0;
      uVar8 = _DAT_24a31f1c[3];
      do {
        iVar5 = drv_cache_read_l2_cache_line(uVar8,iVar4 + 0x403de24);
        if (iVar5 != 0) {
          *(uint *)(iVar4 + 0x403de20) = uVar8 & 0xffffffc0;
        }
        iVar4 = iVar4 + -0x44;
        uVar8 = uVar8 - 0x40;
      } while (iVar4 != -0x110);
      ex_set_step_logging(0x18);
      cm2_region_dump(0x263b5b58);
      _DAT_0403dcc0 = 0x263b5b58;
    }
    ex_set_step_logging(0x19);
    if (C0.KScratch3 < 3) {
      *(undefined4 *)
       (*(int *)(&DAT_28b48334 + (C0.KScratch3 - 1) * 0x14 + _DAT_24a8d028 * 0x28) + 0x90) =
           _DAT_24a31f1c[3];
    }
    _DAT_28b47130 = frame->sp;
    iVar4 = *(int *)(&DAT_28b48514 + iVar2 * 4);
    if (iVar4 != 5) break;
    ex_set_step_logging(0x33);
    _DAT_24a31f14 = ECT_Query();
    ex_set_step_logging(0x34);
    puVar1 = _DAT_24a31f1c;
    uVar8 = _DAT_24a31f14;
    if ((_DAT_24a31f14 >> 1 & 1) == 0) {
      if ((_DAT_24a31f14 >> 3 & 1) == 0) {
        if ((_DAT_24a31f14 >> 2 & 1) == 0) {
          if ((_DAT_24a31f14 & 0x30) == 0) {
            *_DAT_24a31f1c = 0x60;
            puVar6 = &DAT_00003105;
          }
          else {
            *_DAT_24a31f1c = 0x67;
            puVar6 = &DAT_00003101;
          }
        }
        else {
          *_DAT_24a31f1c = 0x62;
          puVar6 = &DAT_00003102;
        }
      }
      else {
        *_DAT_24a31f1c = 0x66;
        puVar6 = &DAT_00003109;
      }
    }
    else {
      *_DAT_24a31f1c = 0x65;
      puVar6 = &DAT_00003108;
    }
    uVar3 = 2;
    puVar1[2] = uVar8;
    puVar1[1] = puVar6;
  }
  if (iVar4 != 2) {
    if (iVar4 == 4) goto LAB_90b80746;
    uVar8 = frame->cause >> 2 & 0x1f;
    if (iVar4 == 1) {
      if (uVar8 == 2) {
        uVar8 = 0x22;
        goto LAB_90b80740;
      }
      if (uVar8 == 3) {
        uVar8 = 0x23;
        goto LAB_90b80740;
      }
    }
    if (uVar8 != 9) goto LAB_90b80740;
    ex_set_step_logging(0x1a);
    _DAT_263b5bc4 = read_bad_instr_low();
    uVar7 = _DAT_263b5bc4 & 0x7ffff;
    if ((_DAT_263b5bc4 & 0xfc000000) == 0x10000000) {
      uVar7 = _DAT_263b5bc4 >> 0x10 & 7;
    }
    if (uVar7 == 1) {
      uVar7 = kal_fatal_error_handler_int(frame->a0,frame->a1);
    }
    if (0x12 < uVar7 - 2) goto LAB_90b80742;
    kal_assert_handler(frame);
  }
  uVar8 = 0x21;
LAB_90b80740:
  do {
    uVar7 = 0xffffffff;
LAB_90b80742:
    kal_exception_handler(uVar8,uVar7);
LAB_90b80746:
    uVar8 = 0x20;
  } while( true );
}
```

`exception_enter_setup` internally calls `ex_backup_exception_registers`.
```c
void ex_backup_exception_registers(ex_reg_frame *frame,int param_2,undefined1 param_3)

{
  undefined2 uVar1;
  int ret;
  undefined4 uVar2;
  int iVar3;
  int iStack_28;
  undefined1 auStack_24 [4];
  
  ret = EMM_GetBufInfo(&iStack_28,auStack_24,0);
  iVar3 = _DAT_24a8d028;
  if (ret == 1) {
    if (param_2 != _DAT_24a8d028) {
      if (param_2 != 0xb) {
        iVar3 = param_2;
      }
      __wrap_memcpy(iStack_28 + iVar3 * 0xcc + 0xbcc,frame,0xbc);
      ret = param_2 * 0x28;
      iStack_28 = iStack_28 + iVar3 * 0xcc;
      *(char *)(iStack_28 + 0xbbc) = (char)param_2;
      *(undefined1 *)(iStack_28 + 0xbbd) = param_3;
      *(undefined *)(iStack_28 + 0xbbe) = (&DAT_28b48340)[ret];
      uVar1 = *(undefined2 *)(&DAT_28b48342 + ret);
      *(char *)(iStack_28 + 0xbc0) = (char)uVar1;
      *(char *)(iStack_28 + 0xbc1) = (char)((ushort)uVar1 >> 8);
      uVar2 = *(undefined4 *)(&DAT_28b48338 + ret);
      *(char *)(iStack_28 + 0xbc4) = (char)uVar2;
      *(char *)(iStack_28 + 0xbc5) = (char)((uint)uVar2 >> 8);
      *(char *)(iStack_28 + 0xbc6) = (char)((uint)uVar2 >> 0x10);
      *(char *)(iStack_28 + 0xbc7) = (char)((uint)uVar2 >> 0x18);
      return;
    }
    __wrap_memcpy(iStack_28 + 0x738,frame,0x80);
    *(char *)(iStack_28 + 0x683) = (char)_DAT_24a8d024;
    *(char *)(iStack_28 + 0x682) = (char)param_2;
    *(undefined *)(iStack_28 + 0x91c) = (&DAT_28b48340)[iVar3 * 0x28];
    *(char *)(iStack_28 + 0x7b8) = (char)frame->_rsvd0;
    *(undefined1 *)(iStack_28 + 0x7b9) = *(undefined1 *)((int)&frame->_rsvd0 + 1);
    *(undefined1 *)(iStack_28 + 0x7ba) = *(undefined1 *)((int)&frame->_rsvd0 + 2);
    *(undefined1 *)(iStack_28 + 0x7bb) = *(undefined1 *)((int)&frame->_rsvd0 + 3);
    *(char *)(iStack_28 + 0x7bc) = (char)frame->_rsvd1;
    *(undefined1 *)(iStack_28 + 0x7bd) = *(undefined1 *)((int)&frame->_rsvd1 + 1);
    *(undefined1 *)(iStack_28 + 0x7be) = *(undefined1 *)((int)&frame->_rsvd1 + 2);
    *(undefined1 *)(iStack_28 + 0x7bf) = *(undefined1 *)((int)&frame->_rsvd1 + 3);
    *(char *)(iStack_28 + 0x7e4) = (char)frame->status;
    *(undefined1 *)(iStack_28 + 0x7e5) = *(undefined1 *)((int)&frame->status + 1);
    *(undefined1 *)(iStack_28 + 0x7e6) = *(undefined1 *)((int)&frame->status + 2);
    *(undefined1 *)(iStack_28 + 0x7e7) = *(undefined1 *)((int)&frame->status + 3);
    *(char *)(iStack_28 + 0x850) = (char)frame->cause;
    *(undefined1 *)(iStack_28 + 0x851) = *(undefined1 *)((int)&frame->cause + 1);
    *(undefined1 *)(iStack_28 + 0x852) = *(undefined1 *)((int)&frame->cause + 2);
    *(undefined1 *)(iStack_28 + 0x853) = *(undefined1 *)((int)&frame->cause + 3);
    *(char *)(iStack_28 + 0x854) = (char)frame->epc;
    *(undefined1 *)(iStack_28 + 0x855) = *(undefined1 *)((int)&frame->epc + 1);
    *(undefined1 *)(iStack_28 + 0x856) = *(undefined1 *)((int)&frame->epc + 2);
    *(undefined1 *)(iStack_28 + 0x857) = *(undefined1 *)((int)&frame->epc + 3);
    *(char *)(iStack_28 + 0x858) = (char)frame->error_epc;
    *(undefined1 *)(iStack_28 + 0x859) = *(undefined1 *)((int)&frame->error_epc + 1);
    *(undefined1 *)(iStack_28 + 0x85a) = *(undefined1 *)((int)&frame->error_epc + 2);
    *(undefined1 *)(iStack_28 + 0x85b) = *(undefined1 *)((int)&frame->error_epc + 3);
    *(char *)(iStack_28 + 0x840) = (char)frame->bad_vaddr;
    *(undefined1 *)(iStack_28 + 0x841) = *(undefined1 *)((int)&frame->bad_vaddr + 1);
    *(undefined1 *)(iStack_28 + 0x842) = *(undefined1 *)((int)&frame->bad_vaddr + 2);
    *(undefined1 *)(iStack_28 + 0x843) = *(undefined1 *)((int)&frame->bad_vaddr + 3);
    *(char *)(iStack_28 + 0x868) = (char)frame->count;
    *(undefined1 *)(iStack_28 + 0x869) = *(undefined1 *)((int)&frame->count + 1);
    *(undefined1 *)(iStack_28 + 0x86a) = *(undefined1 *)((int)&frame->count + 2);
    *(undefined1 *)(iStack_28 + 0x86b) = *(undefined1 *)((int)&frame->count + 3);
    *(char *)(iStack_28 + 0x890) = (char)frame->vpe_control;
    *(undefined1 *)(iStack_28 + 0x891) = *(undefined1 *)((int)&frame->vpe_control + 1);
    *(undefined1 *)(iStack_28 + 0x892) = *(undefined1 *)((int)&frame->vpe_control + 2);
    *(undefined1 *)(iStack_28 + 0x893) = *(undefined1 *)((int)&frame->vpe_control + 3);
    *(char *)(iStack_28 + 0x85c) = (char)frame->bad_instr;
    *(undefined1 *)(iStack_28 + 0x85d) = *(undefined1 *)((int)&frame->bad_instr + 1);
    *(undefined1 *)(iStack_28 + 0x85e) = *(undefined1 *)((int)&frame->bad_instr + 2);
    *(undefined1 *)(iStack_28 + 0x85f) = *(undefined1 *)((int)&frame->bad_instr + 3);
    *(char *)(iStack_28 + 0x860) = (char)frame->bad_instr_x;
    *(undefined1 *)(iStack_28 + 0x861) = *(undefined1 *)((int)&frame->bad_instr_x + 1);
    *(undefined1 *)(iStack_28 + 0x862) = *(undefined1 *)((int)&frame->bad_instr_x + 2);
    *(undefined1 *)(iStack_28 + 0x863) = *(undefined1 *)((int)&frame->bad_instr_x + 3);
  }
  return;
}
```
`ex_backup_exception_registers` obtains the register storage buffer through `EMM_GetBufInfo` and saves the registers to that buffer.
```c
undefined4 EMM_GetBufInfo(undefined4 *param_1,int *param_2,int param_3)

{
  undefined4 uVar1;
  int iVar2;
  
  uVar1 = 0;
  if (DAT_28b605c5 == -0x80) {
    if (param_3 == 0) {
      *param_1 = _DAT_28b6058c;
      iVar2 = _DAT_28b60590;
    }
    else if (param_3 == 2) {
      *param_1 = _DAT_28b60594;
      iVar2 = 0xc00;
    }
    else {
      *param_1 = _DAT_28b605b4;
      iVar2 = _DAT_28b605b8 << 2;
    }
    uVar1 = 1;
    *param_2 = iVar2;
  }
  return uVar1;
}
```
Therefore, the base address of the EMM buffer can be determined by reading the pointer stored at `0x28b6058c` in the memory dump. Reading the corresponding register offsets within this buffer makes it possible to reconstruct the CPU register state at the time of the exception.

## 4. Crash Dump Generation 

This section examines how the dump file is constructed.

### 4.1 Exception Processing

The previously discussed `stack_system_error` calls `exception_handler`, which handles different types of exceptions according to the argument it receives.
```c
void exception_handler(int ex_id)

{
  ex_set_step_logging(0x35);
  if (ex_id == 4) {
    ex_set_flowstep(6);
    ex_init_dsp_exrecord();
    ex_set_flowstep(10);
    ex_ondemand_op();
  }
  else if (ex_id == 5) {
    ex_set_flowstep(0xb);
    ex_stophw_comm();
    ex_set_flowstep(0xc);
    ex_ondemand_op();
  }
  else if (ex_id == 6) {
    ex_ondemand_op();
  }
  else {
    if (1 < C0.KScratch3) {
      nested_exception_handler(ex_id);
      do {
      } while( true );
    }
    ex_set_flowstep(0);
    ex_init_exrecord(ex_id);
    ex_set_flowstep(1);
    ex_post_init_exrecord();
    ex_set_flowstep(2);
    ex_ext_cc_comm();
    ex_set_flowstep(3);
    ex_process(ex_id);
    ex_set_flowstep(4);
    ex_reboot();
  }
  do {
  } while( true );
}
```
`exception_handler` calls `ex_reboot`, which performs cleanup and prepares the dump just before the modem reboots. It first removes sensitive information through `ex_remove_sensitive_for_dump`. It then notifies the AP of the exception via CCCI by calling `call_ccci_exception_info_passed`, before invoking `tst_system_assertion_handler` to generate the memory dump.

```c
void ex_reboot(void)

{
  int iVar1;
  char *pcVar2;
  char *pcVar3;
  
  pcVar3 = "";
  ex_set_step_logging(0x600);
  iVar1 = ex_isNested();
  pcVar2 = "";
  if (iVar1 != 0) {
    pcVar2 = "[Nested]";
  }
  _dhl_index_trace(2,0x59,0x5900369,&DAT_918c7698,pcVar2);
  KickWDT();
  iVar1 = ex_isNested();
  pcVar2 = "";
  if (iVar1 != 0) {
    pcVar2 = "[Nested]";
  }
  _dhl_index_trace(2,0x59,0x590036a,&DAT_918c7698,pcVar2);
  _dhl_index_trace(2,0x59,0x59003b6,0);
  ex_set_step_logging(0x601);
  ex_remove_sensitive_for_dump();
  _dhl_index_trace(2,0x59,0x59003b7,0);
  iVar1 = ex_isNested();
  pcVar2 = "";
  if (iVar1 != 0) {
    pcVar2 = "[Nested]";
  }
  _dhl_index_trace(2,0x59,0x5900369,&DAT_918c7698,pcVar2);
  ex_set_step_logging(0x602);
  KickWDT();
  iVar1 = ex_isNested();
  pcVar2 = "";
  if (iVar1 != 0) {
    pcVar2 = "[Nested]";
  }
  _dhl_index_trace(2,0x59,0x590036a,&DAT_918c7698,pcVar2);
  _dhl_index_trace(2,0x59,0x59003f3,0);
  ex_set_step_logging(0x603);
  SST_SSF_Deinit();
  _dhl_index_trace(2,0x59,0x59003f4,0);
  _dhl_index_trace(2,0x59,0x59003ac,0);
  ex_set_step_logging(0x604);
  INT_ExceptionResetExcSP();
  _dhl_index_trace(2,0x59,0x59003ad,0);
  _dhl_index_trace(2,0x59,0x59003aa,0);
  ex_set_step_logging(0x605);
  EMM_Write_ExceptRecord();
  _dhl_index_trace(2,0x59,0x59003ab,0);
  ex_reboot4mp();
  ex_set_step_logging(0x606);
  _dhl_index_trace(2,0x59,0x59003b4,0);
  ex_set_step_logging(0x607);
  ex_init_dump();
  _dhl_index_trace(2,0x59,0x59003b5,0);
  iVar1 = ex_isNested();
  pcVar2 = "";
  if (iVar1 != 0) {
    pcVar2 = "[Nested]";
  }
  _dhl_index_trace(2,0x59,0x5900369,&DAT_918c7698,pcVar2);
  ex_set_step_logging(0x608);
  KickWDT();
  iVar1 = ex_isNested();
  pcVar2 = "";
  if (iVar1 != 0) {
    pcVar2 = "[Nested]";
  }
  _dhl_index_trace(2,0x59,0x590036a,&DAT_918c7698,pcVar2);
  _dhl_index_trace(2,0x59,0x590039a,0);
  ex_set_step_logging(0x609);
  call_ccci_exception_info_passed();
  ex_set_step_logging(0x619);
  _dhl_index_trace(2,0x59,0x590039b,0);
  iVar1 = ex_isNested();
  pcVar2 = "";
  if (iVar1 != 0) {
    pcVar2 = "[Nested]";
  }
  _dhl_index_trace(2,0x59,0x5900369,&DAT_918c7698,pcVar2);
  ex_set_step_logging(0x61a);
  KickWDT();
  iVar1 = ex_isNested();
  if (iVar1 != 0) {
    pcVar3 = "[Nested]";
  }
  _dhl_index_trace(2,0x59,0x590036a,&DAT_918c7698,pcVar3);
  _dhl_index_trace(2,0x59,0x59003d5,0);
  ex_set_step_logging(0x61b);
  ex_switchWDT_phase2();
  _dhl_index_trace(2,0x59,0x59003c7,0);
  ex_set_flowstep(5);
  ex_set_step_logging(0x7ff);
  if (_DAT_28b470a0 == 1) {
	    EMM_Set_RebootPattern();
  }
  tst_system_assertion_handler();
  do {
  } while( true );
}
```
`tst_system_assertion_handler` operates only on the main exception VPE and selects a path according to the configured dump mode. In USB mode, it invokes `dhl_cmd_usb_memory_dump`, whereas in SD/local mode, it calls `dhl_query_and_dump_memory` directly. Both paths ultimately converge on `dhl_query_and_dump_memory`, which generates the actual memory dump.

```c
void tst_system_assertion_handler(void)

{
  int ret;
  int iVar1;
  int *piVar2;
  undefined4 *puVar3;
  undefined1 auStack_11 [5];
  
  iVar1 = C0.TraceDBPC;
  ret = sst_get_main_exception_vpe();
  if (ret == iVar1) {
    auStack_11[0] = 0x20;
    for (piVar2 = _DAT_24f10518; piVar2 != (int *)0x0; piVar2 = (int *)*piVar2) {
      iVar1 = piVar2[2];
      if ((iVar1 != 0) && (*(code **)(iVar1 + 0x24) != entry)) {
        (**(code **)(iVar1 + 0x24))(iVar1,0xe,auStack_11,1);
      }
    }
    dhl_KickWDT();
    _DAT_24f10514 = _DAT_24f10514 + 1;
    if (_DAT_24f10578 != 0) {
      auStack_11[0] = 0x21;
      for (piVar2 = _DAT_24f10518; piVar2 != (int *)0x0; piVar2 = (int *)*piVar2) {
        iVar1 = piVar2[2];
        if ((iVar1 != 0) && (*(code **)(iVar1 + 0x24) != entry)) {
          (**(code **)(iVar1 + 0x24))(iVar1,0xe,auStack_11,1);
        }
      }
      dhl_KickWDT();
      if (DAT_24f10736 != '\0') {
        dhl_cmd_handle_wdt_reset();
      }
    }
    if (_DAT_24f10514 < 2) {
      dhl_ex_output_diagnosis_info();
    }
    if (_DAT_24f1062c - 1U < 2) {
      do {
        auStack_11[0] = 0x30;
        for (puVar3 = _DAT_24f10518; puVar3 != (undefined4 *)0x0; puVar3 = (undefined4 *)*puVar3) {
          iVar1 = puVar3[2];
          if ((iVar1 != 0) && (*(code **)(iVar1 + 0x24) != entry)) {
            (**(code **)(iVar1 + 0x24))(iVar1,0xe,auStack_11,1);
          }
        }
        if ((2 < _DAT_24f025c8) && (_DAT_24f025cc != entry)) {
          (*_DAT_24f025cc)(_DAT_24f025d0,"EX: TSA SD memdump",auStack_11[0]);
        }
        dhl_query_and_dump_memory(0,0);
        DAT_24f10730 = '\0';
        auStack_11[0] = 0x32;
        for (puVar3 = _DAT_24f10518; puVar3 != (undefined4 *)0x0; puVar3 = (undefined4 *)*puVar3) {
          iVar1 = puVar3[2];
          if ((iVar1 != 0) && (*(code **)(iVar1 + 0x24) != entry)) {
            (**(code **)(iVar1 + 0x24))(iVar1,0xe,auStack_11,1);
          }
        }
      } while (DAT_24f10730 == '\x01');
    }
    else if ((_DAT_24f1062c == 0) && (DAT_24f030c4 == 0x1)) {
      dhl_cmd_usb_memory_dump(0);
    }
    if ((2 < _DAT_24f025c8) && (_DAT_24f025cc != entry)) {
      (*_DAT_24f025cc)(_DAT_24f025d0,"EX: TSA complete",auStack_11[0]);
    }
    dhl_ex_poll_restart();
    do {
      iVar1 = dhl_ex_poll(0);
    } while (iVar1 != 0);
    dhl_cmd_handle_wdt_reset();
  }
  return;
}
```

### 4.2 Dump Flow


`dhl_query_and_dump_memory` is the top-level function responsible for generating the actual memory dump. Its operation can be divided into three main stages. First, it determines which memory regions to dump and writes the EDBGINFO header. It then iterates through these regions, queries their memory ranges, and outputs the resulting data in chunks. Finally, it outputs the remaining data.
 
 ```c
void dhl_query_and_dump_memory(undefined4 param_1,int param_2)

{
  int len;
  int ret;
  int iVar1;
  undefined4 addr;
  uint type;
  undefined1 *puVar2;
  undefined4 uVar3;
  int iStack_654;
  undefined4 uStack_63c;
  undefined4 config;
  undefined4 uStack_634;
  undefined1 auStack_630 [4];
  int iStack_62c;
  int aiStack_628 [384];
  uint count;
  undefined4 idx;
  
  idx = _DAT_24f10724;
  config = 0;
  uStack_634 = 0;
  if ((1 < _DAT_24f025c8) && (_DAT_24f025cc != entry)) {
    (*_DAT_24f025cc)(_DAT_24f025d0,"[MDMP] dump_tbl_idx : %d",_DAT_24f10724);
  }
  ret = dhl_mdmp_decide_region_config(idx,&config);
  dhl_mdmp_tlv_header(&config);
  if (ret == 1) {
    type = 0;
    iStack_654 = 0;
    do {
      uStack_63c = 0;
      count = type;
      if ((param_2 != 1) || (type - 3 < 2)) {
        switch(type) {
        case 0:
          iVar1 = tst_query_sys_mem(auStack_630,&uStack_63c,0x180,1);
          uVar3 = 1;
          break;
        case 1:
          iVar1 = tst_query_sys_mem(auStack_630,&uStack_63c,0x180,2);
          uVar3 = 2;
          break;
        case 2:
          iVar1 = tst_query_sys_mem(auStack_630,&uStack_63c,0x180,3);
          uVar3 = 3;
          break;
        case 3:
          _DAT_24a21190 = 3;
          iVar1 = tst_query_swla_mem(auStack_630,&uStack_63c,0x180,5);
          uVar3 = 5;
          break;
        case 4:
          _DAT_24a21190 = 4;
          iVar1 = tst_query_swla_mem(auStack_630,&uStack_63c,0x180,6);
          uVar3 = 6;
          break;
        case 5:
          _DAT_24a21190 = 5;
          iVar1 = tst_query_swla_mem(auStack_630,&uStack_63c,0x180,7);
          uVar3 = 7;
          break;
        case 6:
          _DAT_24a21190 = 6;
          iVar1 = tst_query_swla_mem(auStack_630,&uStack_63c,0x180,8);
          uVar3 = 8;
          break;
        case 7:
          _DAT_24a21190 = 7;
          iVar1 = tst_query_swla_mem(auStack_630,&uStack_63c,0x180,0xb);
          uVar3 = 0xb;
          break;
        case 8:
          _DAT_24a21190 = 8;
          iVar1 = tst_query_swla_mem(auStack_630,&uStack_63c,0x180,0xc);
          uVar3 = 0xc;
          break;
        default:
          uVar3 = 0;
LAB_902f4d3c:
          iVar1 = 0;
          break;
        case 10:
          _DAT_24a21190 = 10;
          iVar1 = tst_query_swla_mem(auStack_630,&uStack_63c,0x180,0xd);
          uVar3 = 0xd;
          break;
        case 0xb:
          _DAT_24a21190 = 0xb;
          iVar1 = tst_query_swla_mem(auStack_630,&uStack_63c,0x180,0xe);
          uVar3 = 0xe;
          break;
        case 0xc:
          _DAT_24a21190 = 0xc;
          iVar1 = tst_query_swla_mem(auStack_630,&uStack_63c,0x180,0xf);
          uVar3 = 0xf;
          break;
        case 0xd:
          _DAT_24a21190 = 0xd;
          iVar1 = tst_query_swla_mem(auStack_630,&uStack_63c,0x180,0x10);
          uVar3 = 0x10;
          break;
        case 0xe:
          iVar1 = tst_query_sys_mem(auStack_630,&uStack_63c,0x180,0x11);
          uVar3 = 0x11;
          break;
        case 0xf:
          iVar1 = tst_query_sys_mem(auStack_630,&uStack_63c,0x180,0x12);
          uVar3 = 0x12;
          break;
        case 0x10:
          iVar1 = tst_query_sys_mem(auStack_630,&uStack_63c,0x180,0x13);
          uVar3 = 0x13;
          break;
        case 0x11:
          iVar1 = tst_query_sys_mem(auStack_630,&uStack_63c,0x180,0x14);
          uVar3 = 0x14;
          break;
        case 0x12:
          iVar1 = tst_query_sys_mem(auStack_630,&uStack_63c,0x180,0x15);
          uVar3 = 0x15;
          break;
        case 0x13:
          iVar1 = tst_query_sys_mem(auStack_630,&uStack_63c,0x180,0x16);
          uVar3 = 0x16;
          break;
        case 0x14:
          iVar1 = tst_query_sys_mem(auStack_630,&uStack_63c,0x180,0x17);
          uVar3 = 0x17;
          break;
        case 0x15:
          iVar1 = tst_query_sys_mem(auStack_630,&uStack_63c,0x180,0x18);
          uVar3 = 0x18;
          break;
        case 0x16:
          iVar1 = tst_query_sys_mem(auStack_630,&uStack_63c,0x180,0x19);
          uVar3 = 0x19;
          break;
        case 0x17:
          iVar1 = tst_query_sys_mem(auStack_630,&uStack_63c,0x180,0x1a);
          uVar3 = 0x1a;
          break;
        case 0x18:
          iVar1 = tst_query_sys_mem(auStack_630,&uStack_63c,0x180,0x1b);
          uVar3 = 0x1b;
          break;
        case 0x19:
          ret = tst_query_bb_mem(auStack_630,&uStack_63c,0x180,iStack_654,0xbf,4);
          if (ret == 0) {
            uVar3 = 4;
            goto LAB_902f4d3c;
          }
          iVar1 = 1;
          if (ret == 1) {
            uVar3 = 4;
            iStack_654 = iStack_654 + 0xbf;
            count = 0x18;
          }
          else {
            uVar3 = 4;
          }
        }
        if (_DAT_24f1062c == 0) {
          dhl_send_mem_type_ilm(uVar3,&DAT_00002006);
        }
        if ((1 < _DAT_24f025c8) && (_DAT_24f025cc != entry)) {
          (*_DAT_24f025cc)(_DAT_24f025d0,"[MDMP] Query Memory Type : %d, Query Result : %d",count,
                           iVar1);
        }
        if (_DAT_24f1062c == 0) {
          _dhl_index_trace(0,0x59,0x5900464,&PTR_DAT_918c7614,count,iVar1);
          if (iVar1 == 1) {
LAB_902f4a6a:
            if ((type - 3 < 6) || (type - 10 < 4)) {
              ret = iStack_62c;
              if ((1 < _DAT_24f025c8) && (_DAT_24f025cc != entry)) {
                (*_DAT_24f025cc)(_DAT_24f025d0,"[MDMP] Dump SWLA");
              }
              if (_DAT_24f1062c == 0) {
                _dhl_index_trace(0,0x59,0x5900465,&PTR_DAT_918c87b0,type,0xeeddbbaa,0);
              }
              dhl_mdmp_swla_format_output(aiStack_628,type,ret);
            }
            else {
              ret = iStack_62c;
              if ((1 < _DAT_24f025c8) && (_DAT_24f025cc != entry)) {
                (*_DAT_24f025cc)(_DAT_24f025d0,"[MDMP] numberOfPages: %d",iStack_62c);
              }
              puVar2 = auStack_630;
              for (iVar1 = 0; iVar1 != ret; iVar1 = iVar1 + 1) {
                addr = *(undefined4 *)(puVar2 + 8);
                len = *(int *)(puVar2 + 0xc);
                if ((1 < _DAT_24f025c8) && (_DAT_24f025cc != entry)) {
                  (*_DAT_24f025cc)(_DAT_24f025d0,"[MDMP][%x][%x] Addr:%x, Len:%x",type,iVar1,addr,
                                   len);
                }
                if (_DAT_24f1062c == 0) {
                  _dhl_index_trace(0,0x59,0x5900465,&PTR_DAT_918c87b0,type,addr,len);
                }
                if (len != 0) {
                  dhl_mdmp_normal_fromat_output(type & 0xff,addr,len);
                }
                puVar2 = puVar2 + 8;
              }
            }
          }
          if (_DAT_24f1062c == 0) {
            dhl_send_mem_type_ilm(uVar3,&DAT_00002007);
          }
        }
        else if (iVar1 == 1) goto LAB_902f4a6a;
      }
      type = count + 1;
    } while (type < 0x1b);
  }
  if (config._2_1_ == 1) {
    if ((1 < _DAT_24f025c8) && (_DAT_24f025cc != entry)) {
      (*_DAT_24f025cc)(_DAT_24f025d0,"[MDMP] selected symbol dump start");
    }
    dhl_selected_symbol_dump(idx);
  }
  dhl_mdmp_output_by_mode(0x24a1f188,6);
  return;
}
 ```
`dhl_mdmp_decide_region_config` selects a profile that determines which memory regions to dump based on `_DAT_24f10724`. This is where the choice between a mini dump and a full dump is made.

`dhl_mdmp_tlv_header` writes the EDBGINFO header (magic, version, and TLV elements) at the beginning of the file. All subsequent `0xCE` chunks follow this header.

Region indices from `0` to `0x1a` are each mapped to a memory-type query. System memory is handled by `tst_query_sys_mem`, SWLA logging memory by `tst_query_swla_mem`, and baseband DRAM by `tst_query_bb_mem`. Each query determines the address ranges associated with the corresponding memory region at runtime and returns a list of pages represented as `(addr, len)` pairs.

SWLA regions are processed by `dhl_mdmp_swla_format_output`. For other memory regions, the function iterates over the page list and calls `dhl_mdmp_normal_fromat_output` for each page with a nonzero length.

### 4.3 Dump Chunk Format

The dump file consists of an `EDBGINFO` header followed by a series of chunks. Each chunk contains a header identifying the memory region it represents, followed by the actual memory data. By parsing this format, the debugger can inspect the dump as a representation of modem memory.

The EDBGINFO header is written at the beginning of the file by `dhl_mdmp_tlv_header`.
```c
strcpy(buf, "EDBGINFO");        // +0x0  magic (8 bytes)
*(u32 *)(buf + 8) = 5;          // +0x8  version = 5
```

The chunk header is assembled for each memory page by `dhl_mdmp_pack_header`.

```c
int dhl_mdmp_pack_header
              (undefined1 *tmp_buf,uint mem_type,undefined4 addr,int flag,undefined4 param_5,
              uint len)

{
  uint uVar1;
  char *pcVar2;
  undefined1 *puVar3;
  undefined1 *puVar4;
  undefined4 uStack_3c;
  undefined4 uStack_38;
  undefined4 auStack_34 [4];
  undefined2 uStack_22;
  
  *tmp_buf = 0xce;
  if (flag == 1) {
    mem_type = mem_type | 0x80;
  }
  tmp_buf[1] = (char)mem_type;
  uStack_3c = len;
  uStack_38 = param_5;
  auStack_34[0] = addr;
  if ((3 < _DAT_24f025c8) && (_DAT_24f025cc != entry)) {
    (*_DAT_24f025cc)(_DAT_24f025d0,"[MDMP][PACK HEADER] dump mem type = %x ",mem_type);
  }
  __wrap_memcpy(tmp_buf + 2,auStack_34,4);
  if ((3 < _DAT_24f025c8) && (_DAT_24f025cc != entry)) {
    (*_DAT_24f025cc)(_DAT_24f025d0,"[MDMP][PACK HEADER] dump addr = %x ",auStack_34[0]);
  }
  puVar3 = tmp_buf + 6;
  if (flag == 1) {
    puVar3 = tmp_buf + 10;
    __wrap_memcpy(tmp_buf + 6,&uStack_38,4);
  }
  uVar1 = uStack_3c;
  puVar4 = puVar3 + 2;
  if (uStack_3c < 0xffff) {
    *puVar3 = (undefined1)uStack_3c;
    puVar3[1] = uStack_3c._1_1_;
    if ((_DAT_24f025c8 < 4) || (_DAT_24f025cc == entry)) goto LAB_902f40fc;
    pcVar2 = "[MDMP][PACK HEADER] len = %x ";
  }
  else {
    *puVar3 = 0xff;
    puVar3[1] = 0xff;
    uStack_22 = 0xffff;
    __wrap_memcpy(puVar4,&uStack_3c);
    puVar4 = puVar3 + 6;
    if ((_DAT_24f025c8 < 4) || (_DAT_24f025cc == entry)) goto LAB_902f40fc;
    pcVar2 = "[MDMP][PACK HEADER] len > FFFF , len = %x ";
  }
  (*_DAT_24f025cc)(_DAT_24f025d0,pcVar2,uVar1);
LAB_902f40fc:
  return (int)puVar4 - (int)tmp_buf;
}
```

Each chunk header begins with a `0xCE` marker, followed by a one-byte memory type and a four-byte address. The length field is normally two bytes, and the header supports two extensions. The format can be represented by the following structure:
```c
struct mdmp_chunk {
    uint8_t  marker;       // 0xCE
    uint8_t  mem_type;     // low 7 bits = type; bit7 (0x80) = addr2 present
    uint32_t addr;

    // --- extension 1 ---
    uint32_t addr2;

    // --- length field ---
    //   len <  0xFFFF :  uint16_t len
    //   len >= 0xFFFF :  uint16_t 0xFFFF;  uint32_t len
    uint16_t len;          
    uint8_t  data[];       // len bytes
};
```
`dhl_mdmp_pack_header` returns the size of the assembled header. The header is then written using this length, followed by the actual memory data.

## 5. Crash Dump Encoding

This section examines how the AP receives dump data from the CP and stores it in a file.

### 5.1 emdlogger

`emdlogger` is a userspace daemon running on the AP. It collects modem runtime logs and crash/exception dumps through CCCI (Cross-Core Communication Interface) and stores them under `/data/debuglogger/mdlog1`.

### 5.2 MUXZ Encoding

When the modem crashes, the post-dump reader retrieves the dump from shared memory. The retrieved dump is then encoded in the `.muxz` format by `onReceiveLogData`.
```c
/* emdlogger::LogWriter::onReceiveLogData(char const*, unsigned int, unsigned char) */

void __thiscall
emdlogger::LogWriter::onReceiveLogData(LogWriter *this,char *param_1,uint param_2,uchar param_3)

{
  uint *puVar1;
  uint uVar2;
  long lVar3;
  int iVar4;
  ulong uVar5;
  ulong uVar6;
  ulong uVar7;
  ulong uVar8;
  ulong local_70;
  long local_68;
  
  uVar7 = (ulong)param_3;
  uVar5 = (ulong)param_2;
  lVar3 = tpidr_el0;
  local_68 = *(long *)(lVar3 + 0x28);
  if (*(int *)(this + 0x424) == 0) {
    if (*(int *)(this + 0x43c) == 0) {
      if ((int)(uint)param_3 < *(int *)(this + 0x348)) {
        if (*(int *)(this + 0x8d4) == 0) {
          *(undefined4 *)(this + uVar7 * 4 + 0x3c8) = 1;
          uVar5 = saveLogFile(this,param_1,uVar5,uVar7,*(undefined4 *)(this + 0x418));
          if (*(int *)(this + 0x418) == 1) {
            uVar5 = uVar5 & 0xffffffff;
            usleep(1000);
          }
          *(undefined4 *)(this + uVar7 * 4 + 0x3c8) = 0;
        }
        else {
          uVar6 = snappy::MaxCompressedLength(uVar5);
          local_70 = uVar6;
          pthread_mutex_lock((pthread_mutex_t *)(this + 0x8e8));
          uVar8 = (ulong)*(uint *)(*(long *)(this + 0x960) + uVar7 * 4);
          uVar2 = *(uint *)(*(long *)(this + uVar8 * 8 + 0x950) + uVar7 * 4);
          while (0x100000 - uVar2 < uVar6) {
            iVar4 = isEngineerBuildOrPrintLog();
            if (iVar4 != 0) {
              __android_log_print(3,"EMDLOGGER1","onReceive: writer buf is full");
            }
            pthread_cond_wait((pthread_cond_t *)(this + 0x910),(pthread_mutex_t *)(this + 0x8e8));
            __android_log_print(3,"EMDLOGGER1","onReceive: writer buf resume");
            uVar8 = (ulong)*(uint *)(*(long *)(this + 0x960) + uVar7 * 4);
            uVar2 = *(uint *)(*(long *)(this + uVar8 * 8 + 0x950) + uVar7 * 4);
          }
          puVar1 = (uint *)(*(long *)(*(long *)(this + uVar8 * 8 + 0x940) + uVar7 * 8) +
                           (ulong)uVar2);
          snappy_compress(param_1,uVar5,(long)puVar1 + 6,&local_70);
          *puVar1 = param_2 & 0xffffff | (int)local_70 << 0x18;
          *(short *)(puVar1 + 1) = (short)(local_70 >> 8);
          *(int *)(*(long *)(this + (ulong)*(uint *)(*(long *)(this + 0x960) + uVar7 * 4) * 8 +
                                    0x950) + uVar7 * 4) =
               (int)local_70 +
               *(int *)(*(long *)(this + (ulong)*(uint *)(*(long *)(this + 0x960) + uVar7 * 4) * 8 +
                                         0x950) + uVar7 * 4) + 6;
          pthread_cond_signal((pthread_cond_t *)(this + 0x910));
          pthread_mutex_unlock((pthread_mutex_t *)(this + 0x8e8));
          uVar5 = 1;
        }
      }
      else {
        __android_log_print(6,"EMDLOGGER1","onReceive: Invalid buffer id %u, should be in 0~%d",
                            uVar7,*(int *)(this + 0x348) + -1);
        uVar5 = 0;
      }
    }
    else {
      __android_log_print(3,"EMDLOGGER1","onReceive: MDLogger is paused, can\'t save log");
      uVar5 = 0;
    }
  }
  else {
    __android_log_print(3,"EMDLOGGER1",
                        "onReceive: SD card full. pausing logging return true to drop log.");
    uVar5 = 1;
  }
  if (*(long *)(lVar3 + 0x28) == local_68) {
    return;
  }
  __stack_chk_fail(uVar5);
}
```

The output format is determined by the compression flag (`m_bCompress`). When compression is disabled, `saveLogFile` writes an uncompressed `.bin` file. When enabled, the incoming data is compressed in blocks using Snappy and appended to a `.muxz` file. Each block consists of a six-byte header followed by Snappy-compressed data.

### 5.3 MUXZ Format

`onReceiveLogData` accumulates these blocks to produce the final `.muxz` file. The file consists of a magic value, a TLV header, and a sequence of data blocks. Its layout can be represented by the following structures:

```c
// ── MUXZ file layout ──
//   [ magic ][ TLV header elements ][ data blocks ... ]
static const uint8_t MUXZ_MAGIC[4] = { 0x4D, 0x55, 0x5A, 0x1A };   // "MUZ\x1a"

// each header element is a TLV
struct muxz_tlv {
    uint8_t  type;        // element type (see enum)
    uint16_t len;         // value length, little-endian
    uint8_t  value[];     // len bytes
};

enum muxz_tlv_type {
    MUXZ_TLV_END        = 0x00,   // terminator; value = magic (4B) repeated
    MUXZ_VERSION        = 0x01,   // value[0]: 2 = Snappy, 1 = uncompressed
    MUXZ_MAX_BLOCK_SIZE = 0x02,   // u32 = 0x100000 (1 MiB); only when compressed
    MUXZ_FILETIME       = 0x03,   // timestamp string + tz
    MUXZ_SESSION_TIME   = 0x04,
    MUXZ_AP_MD_TIME     = 0x05,   // 29 bytes, AP/MD clock correlation
};

// data block (repeats after the header)
struct muxz_block {
    uint8_t raw_len[3];   // uncompressed length, u24 LE
    uint8_t comp_len[3];  // compressed length,   u24 LE
    uint8_t snappy[];     // comp_len bytes of Snappy frame
};
```

## 6. MTKdebugger

By reversing the dump generation and encoding processes described in the previous sections, MTKdebugger reconstructs memory and register states from crash dumps and presents them through a GDB-style interactive shell.

### 6.1 Commands

Opening a dump with `python3 mtk-debugger.py "dump"` launches an interactive shell, where the reconstructed registers and memory contained in the dump can be inspected using the following commands:

|Command|Description|
|:--|:-:|
|`info`|Display image and container information|
|`regions`|List memory chunks contained in the dump|
|`x/`|Examine memory using GDB-style syntax|
|`tele`|Follow pointer chains and display strings|
|`find`|Search the entire dump for values or strings|
|`regs`|Display register values at the time of the exception|
|`context`|Display the exception code and full register context|
### 6.2 Attach Mode 

Attach mode automates the process of manually retrieving and opening a dump after each crash. It periodically monitors the device’s log directory using ADB, waits for a new crash dump to be fully written, retrieves it, and launches the analysis shell.

When an exception occurs, `emdlogger` creates an empty `MDLog1_<date>` directory. Once the dump has been fully written, the directory is renamed to include the exception reason (e.g., `MDLog1_<date>_EE_INVALID`). Attach mode uses this behavior to skip directories that are not yet ready. It waits until the dump file size stops increasing, indicating that writing is complete, and then uses ADB to pull the dump to the local machine and open it for analysis.

### 6.3 Demo

The following video demonstrates MTKdebugger reconstructing and analyzing a baseband crash dump in practice:

{% include embed/youtube.html id='B5rTNqz_7aU' %}

## 7. Conclusion

In this research, I analyzed the exception handling mechanism and crash dump generation process of the MediaTek baseband. By reverse engineering `emdlogger` on the AP, I also identified the MUXZ file format and its compression scheme. Based on these findings, I developed MTKdebugger, a tool capable of reconstructing CPU register and memory states from baseband crash dumps without requiring root access.

MTKdebugger was developed based on the MT6855 firmware. Register storage locations and exception context layouts may differ across firmware versions. Researchers working with other MediaTek basebands can extend MTKdebugger’s coverage by analyzing the exception handling structure of their target firmware and adding a corresponding profile.

If needed, future extensions could include heap inspection based on an analysis of the baseband’s heap allocator, as well as additional debugging features for task and stack analysis.

I hope MTKdebugger will serve as a useful tool for future security research on MediaTek basebands.