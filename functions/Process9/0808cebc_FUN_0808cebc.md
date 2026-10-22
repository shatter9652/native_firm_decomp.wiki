# `FUN_0808cebc`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0808cebc` |
| Size | `0x4e0` bytes |
| Kind | regular |
| Source | [`0808cebc_FUN_0808cebc.c`](../../../src/Process9/c/0808cebc_FUN_0808cebc.c) |

## Signature

```c
undefined8 FUN_0808cebc(void);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `08061a0e FUN_08061a0e`
- `08061c14 FUN_08061c14`
- `08061b0c thunk_FUN_08061b0c`
- `0805d96c CreateEvent`
- `080619ec FUN_080619ec`
- `0804cbda FUN_0804cbda`
- `08070cda FUN_08070cda`

## Referenced data

- `0808d39c undefined4`
- `08094c98 undefined4`
- `0808d3a0 undefined4`
- `0808d3a4 undefined4`
- `0808d3a8 undefined4`
- `080c333c undefined4`
- `080c3340 undefined4`
- `0808d3ac undefined4`
- `0808d3b0 undefined4`
- `0808d3b4 undefined4`
- `0808d3b8 undefined4`
- `08094c9c undefined4`
- `080d90e8 undefined4`
- `08094ca0 undefined4`
- `08094ca4 undefined4`
- `08094ca8 undefined4`
- `080c3348 undefined4`
- `080c3350 undefined4`
- `080c3354 undefined4`
- `080c3358 undefined4`
- `0808d3bc undefined4`
- `0808d3c0 undefined4`
- `0808d3c4 undefined4`
- `08094cac undefined4`
- `0808d3c8 undefined4`
- `0808d3cc undefined4`
- `080cb360 undefined4`
- `0808d3d0 undefined4`
- `0808d3d4 undefined4`
- `08094cb0 undefined4`
- `08094cb4 undefined1`
- ...

## Decompiled body

```c
undefined8 FUN_0808cebc(void)

{
  undefined4 *puVar1;
  undefined4 uVar2;
  undefined4 uVar3;
  int iVar4;
  int iVar5;
  int *piVar6;
  undefined4 *puVar7;
  undefined4 *puVar8;
  undefined4 *puVar9;
  undefined4 uVar10;
  undefined4 uVar11;
  
  puVar9 = DAT_0808d39c;
  *DAT_0808d39c = 0;
  uVar10 = 0;
  iVar5 = nn::svc::CreateEvent((undefined4 *)&stack0xffffffd8,1);
  if (-1 < iVar5) {
    iVar5 = 0;
    *puVar9 = uVar10;
  }
  if (iVar5 < 0) {
    thunk_FUN_08061b0c();
  }
  puVar9 = DAT_0808d3a8;
  *DAT_0808d3a8 = DAT_0808d39c;
  puVar9[1] = 0;
  puVar1 = DAT_0808d3b8;
  uVar10 = DAT_0808d3b4;
  puVar9 = DAT_0808d3b0;
  *DAT_0808d3b0 = DAT_0808d3b4;
  puVar9[1] = uVar10;
  puVar9[2] = uVar10;
  puVar9[3] = uVar10;
  *puVar1 = 0;
  puVar1[2] = 0;
  puVar1[3] = 0xffffffff;
  puVar1[4] = 0xffffffff;
  *DAT_0808d3c0 = DAT_0808d3c4;
  FUN_08061a0e(DAT_0808d3cc,DAT_0808d3c8,8,4);
  puVar9 = DAT_0808d3d4;
  *DAT_0808d3d4 = 0;
  *(undefined1 *)(puVar9 + 1) = 1;
  FUN_08070cda((undefined4 *)(DAT_0808d3dc + 0x28),DAT_0808d3dc,10);
  uVar10 = DAT_0808d3e8;
  puVar9 = DAT_0808d3e4;
  piVar6 = DAT_0808d3e4 + -6;
  *DAT_0808d3e4 = DAT_0808d3e8;
  puVar9[1] = 0;
  FUN_0804cbda((int)puVar9,'\t',piVar6,0,puVar9 + -0x18);
  *puVar9 = DAT_0808d3ec;
  puVar9[5] = 0;
  uVar11 = 0;
  iVar5 = nn::svc::CreateEvent((undefined4 *)&stack0xffffffd8,0);
  if (-1 < iVar5) {
    iVar5 = 0;
    puVar9[5] = uVar11;
  }
  if (iVar5 < 0) {
    thunk_FUN_08061b0c();
  }
  puVar1 = DAT_0808d3f4;
  DAT_0808d3f4[1] = 0;
  puVar1[2] = 0;
  puVar1[3] = 0;
  FUN_08061c14(puVar1 + 3);
  puVar1[6] = 0;
  FUN_08061c14(puVar1 + 6);
  puVar1[9] = 0;
  puVar1[10] = 0;
  FUN_080619ec(puVar1 + 9,0);
  *puVar1 = puVar1 + -0xc;
  iVar5 = DAT_0808d3fc;
  puVar9 = puVar1 + 0xb;
  *puVar9 = uVar10;
  puVar1[0xc] = 0;
  uVar2 = DAT_0808d404;
  uVar11 = DAT_0808d400;
  FUN_0804cbda((int)puVar9,'\x04',(int *)*puVar1,puVar1,iVar5 + 0x400);
  uVar3 = DAT_0808d40c;
  *puVar9 = DAT_0808d40c;
  puVar1[0x10] = uVar11;
  puVar1[0x11] = uVar2;
  uVar2 = DAT_0808d408;
  puVar9 = puVar1 + 0x13;
  *puVar9 = uVar10;
  puVar1[0x14] = 0;
  uVar11 = DAT_0808d414;
  FUN_0804cbda((int)puVar9,'\0',(int *)*puVar1,puVar1,iVar5);
  *puVar9 = DAT_0808d418;
  puVar1[0x18] = uVar11;
  puVar1[0x19] = iVar5 + 0x900;
  puVar7 = puVar1 + 0x1a;
  puVar1[0x1b] = 0;
  puVar1[0x1c] = 0;
  puVar1[0x1d] = 0;
  FUN_08061c14(puVar1 + 0x1d);
  puVar1[0x20] = 0;
  FUN_08061c14(puVar1 + 0x20);
  puVar1[0x23] = 0;
  puVar1[0x24] = 0;
  FUN_080619ec(puVar1 + 0x23,0);
  *puVar7 = puVar1 + -0xc;
  puVar8 = puVar1 + 0x25;
  *puVar8 = uVar10;
  puVar1[0x26] = 0;
  uVar11 = DAT_0808d400;
  puVar9 = DAT_0808d3b0;
  FUN_0804cbda((int)puVar8,'\x01',(int *)*puVar7,puVar7,iVar5 + 0x100);
  *puVar8 = uVar3;
  puVar1[0x2a] = uVar11;
  puVar1[0x2b] = puVar9;
  puVar7 = puVar1 + 0x2d;
  *puVar7 = uVar10;
  puVar1[0x2e] = 0;
  FUN_0804cbda((int)puVar7,'\x02',(int *)puVar1[0x1a],puVar1 + 0x1a,iVar5 + 0x200);
  *puVar7 = uVar3;
  puVar1[0x32] = uVar11;
  puVar1[0x33] = puVar9 + 1;
  puVar7 = puVar1 + 0x35;
  *puVar7 = uVar10;
  puVar1[0x36] = 0;
  FUN_0804cbda((int)puVar7,'\x03',(int *)puVar1[0x1a],puVar1 + 0x1a,iVar5 + 0x300);
  *puVar7 = uVar3;
  puVar1[0x3a] = uVar11;
  puVar1[0x3b] = puVar9 + 2;
  puVar7 = puVar1 + 0x3d;
  *puVar7 = uVar10;
  puVar1[0x3e] = 0;
  uVar11 = DAT_0808d420;
  puVar9 = DAT_0808d3b8;
  FUN_0804cbda((int)puVar7,'\x05',(int *)puVar1[0x1a],puVar1 + 0x1a,iVar5 + 0x500);
  *puVar7 = uVar2;
  puVar1[0x42] = uVar11;
  puVar1[0x43] = puVar9;
  puVar9 = puVar1 + 0x44;
  *puVar9 = uVar10;
  puVar1[0x45] = 0;
  iVar4 = DAT_0808d42c;
  uVar11 = DAT_0808d428;
  FUN_0804cbda((int)puVar9,'\x06',(int *)puVar1[0x1a],puVar1 + 0x1a,iVar5 + 0x600);
  *puVar9 = uVar2;
  puVar1[0x49] = uVar11;
  puVar1[0x4a] = iVar4;
  puVar9 = puVar1 + 0x4b;
  *puVar9 = uVar10;
  puVar1[0x4c] = 0;
  uVar11 = DAT_0808d430;
  FUN_0804cbda((int)puVar9,'\a',(int *)puVar1[0x1a],puVar1 + 0x1a,iVar5 + 0x700);
  uVar3 = DAT_0808d434;
  puVar1[0x50] = uVar11;
  puVar1[0x51] = iVar4 + 0x1c;
  *puVar9 = uVar3;
  puVar9 = DAT_0808d43c;
  *DAT_0808d43c = uVar10;
  puVar9[1] = 0;
  uVar10 = DAT_0808d440;
  FUN_0804cbda((int)puVar9,'\b',(int *)puVar9[-0x39],puVar9 + -0x39,iVar5 + 0x800);
  *puVar9 = uVar2;
  puVar9[5] = uVar10;
  puVar9[6] = iVar4 + 1;
  puVar9 = (undefined4 *)(iVar5 + -0xc);
  *puVar9 = 0;
  FUN_08061c14(puVar9);
  return CONCAT44(DAT_0808d444,puVar9);
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
