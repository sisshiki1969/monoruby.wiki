### test code
```ruby
def fib n
  if n < 3
    1
  else
    fib(n-1) + fib(n-2)
  end
end

puts fib(34)
```
### execution time
```sh
❯ time target/release/monoruby test.rb
real    0m1.136s
user    0m1.135s
sys     0m0.001s
❯ time ruby test.rb
real    0m5.369s
user    0m5.187s
sys     0m0.038s
```
### bytecode
```text
------------------------------------
<fib> /home/monochrome/monoruby/benchmark/app_fib.rb:1
+:00000 init_method reg:3 arg:1 req:1 opt:0 rest:false block:None stack_offset:5
 :00001 _%2 = %1 < 3: i16
 :00002 condnotbr _%2 =>:00005
+:00003 %2 = 1: i32
 :00004 ret %2
+:00005 %2 = %1 - 1: i16
 :00006 %2 = %0.fib(%2;1)
 :00008 %3 = %1 - 2: i16
 :00009 %3 = %0.fib(%3;1)
 :00011 %2 = %2 + %3
 :00012 ret %2
------------------------------------
```
### JIT-compiled assembly
```text
==> start whole compile: <fib> FuncId(218) self_class:Object start:[:00000] /home/monochrome/monoruby/benchmark/app_fib.rb:1
offset:Pos(19704) code: 501 bytes  data: 0 bytes
  00000: push   rbp
  00001: mov    rbp,rsp
  00004: sub    rsp,0x50
  00008: mov    QWORD PTR [r14-0x40],0x4
  00010: mov    QWORD PTR [r14-0x48],0x4
:00000 init_method reg:3 arg:1 req:1 opt:0 rest:false block:None stack_offset:5
:00001 _%2 = %1 < 3: i16                    [Integer][Integer]
  00018: mov    rdi,QWORD PTR [r14-0x38]
  0001c: test   rdi,0x1
  00023: je     0x3b54e
  00029: cmp    rdi,0x7
  0002d: jge    0x3c
:00002 condnotbr _%2 =>:00005
:00003 %2 = 1: i32
:00004 ret %2
  00033: mov    rax,0x3
  0003a: leave  
  0003b: ret    
:00005 %2 = %1 - 1: i16                     [Integer][Integer]
  0003c: mov    rdi,QWORD PTR [r14-0x38]
  00040: test   rdi,0x1
  00047: je     0x3b55d
  0004d: sub    rdi,0x2
  00051: jo     0x3b55d
  00057: mov    QWORD PTR [r14-0x40],rdi
:00006 %2 = %0.fib(%2;1)                    [Object]
  0005b: cmp    DWORD PTR [rip+0xfffffffffffffb62],0xf        # 0xfffffbc4
  00062: je     0x77
  00068: movabs rdi,0x1170000000c
  00072: jmp    0x3b56c
  00077: cmp    DWORD PTR [rip+0xfffffffffffffb52],0x0        # 0xfffffbd0
  0007e: jne    0x3b57b
  00084: mov    QWORD PTR [rsp-0x28],0x0
  0008d: mov    rax,QWORD PTR [r14-0x30]
  00091: mov    QWORD PTR [rsp-0x40],rax
  00096: mov    rax,QWORD PTR [r14-0x40]
  0009a: mov    QWORD PTR [rsp-0x48],rax
  0009f: mov    rdi,0x1
  000a6: mov    QWORD PTR [rsp-0x38],0x0
  000af: movabs rax,0x10004000000da
  000b9: mov    QWORD PTR [rsp-0x30],rax
  000be: movabs r13,0x560698c3a170
  000c8: mov    rdi,QWORD PTR [rbx]
  000cb: lea    rsi,[rsp-0x18]
  000d0: mov    QWORD PTR [rsi],rdi
  000d3: mov    QWORD PTR [rbx],rsi
  000d6: lea    r14,[rsp-0x10]
  000db: mov    QWORD PTR [r14-0x10],r14
  000df: call   0x3b4c8
  000e4: lea    r14,[rbp-0x8]
  000e8: mov    QWORD PTR [rbx],r14
  000eb: mov    r14,QWORD PTR [rbp-0x10]
  000ef: test   rax,rax
  000f2: je     0x3b592
  000f8: mov    QWORD PTR [r14-0x40],rax
:00007 
:00008 %3 = %1 - 2: i16                     [Integer][Integer]
  000fc: mov    rdi,QWORD PTR [r14-0x38]
  00100: test   rdi,0x1
  00107: je     0x3b5a1
  0010d: sub    rdi,0x4
  00111: jo     0x3b5a1
  00117: mov    QWORD PTR [r14-0x48],rdi
:00009 %3 = %0.fib(%3;1)                    [Object]
  0011b: cmp    DWORD PTR [rip+0xfffffffffffffaa2],0xf        # 0xfffffbc4
  00122: je     0x137
  00128: movabs rdi,0x1170000000c
  00132: jmp    0x3b5b0
  00137: cmp    DWORD PTR [rip+0xfffffffffffffa92],0x0        # 0xfffffbd0
  0013e: jne    0x3b5bf
  00144: mov    QWORD PTR [rsp-0x28],0x0
  0014d: mov    rax,QWORD PTR [r14-0x30]
  00151: mov    QWORD PTR [rsp-0x40],rax
  00156: mov    rax,QWORD PTR [r14-0x48]
  0015a: mov    QWORD PTR [rsp-0x48],rax
  0015f: mov    rdi,0x1
  00166: mov    QWORD PTR [rsp-0x38],0x0
  0016f: movabs rax,0x10004000000da
  00179: mov    QWORD PTR [rsp-0x30],rax
  0017e: movabs r13,0x560698c3a170
  00188: mov    rdi,QWORD PTR [rbx]
  0018b: lea    rsi,[rsp-0x18]
  00190: mov    QWORD PTR [rsi],rdi
  00193: mov    QWORD PTR [rbx],rsi
  00196: lea    r14,[rsp-0x10]
  0019b: mov    QWORD PTR [r14-0x10],r14
  0019f: call   0x3b4c8
  001a4: lea    r14,[rbp-0x8]
  001a8: mov    QWORD PTR [rbx],r14
  001ab: mov    r14,QWORD PTR [rbp-0x10]
  001af: test   rax,rax
  001b2: je     0x3b5d6
  001b8: mov    QWORD PTR [r14-0x48],rax
:00010 
:00011 %2 = %2 + %3                         [Integer][Integer]
  001bc: mov    rdi,QWORD PTR [r14-0x40]
  001c0: mov    rsi,QWORD PTR [r14-0x48]
  001c4: test   rdi,0x1
  001cb: je     0x3b5e5
  001d1: test   rsi,0x1
  001d8: je     0x3b5e5
  001de: sub    rdi,0x1
  001e2: add    rdi,rsi
  001e5: jo     0x3b5e5
  001eb: mov    QWORD PTR [r14-0x40],rdi
:00012 ret %2
  001ef: mov    rax,QWORD PTR [r14-0x40]
  001f3: leave  
  001f4: ret    
```