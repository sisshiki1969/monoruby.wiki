### test code
```ruby
def fib(x)
  if x<3 then
      1
  else
      fib(x-1)+fib(x-2)
  end
end;
fib(40)
```
### execution time
```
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
```
FuncId(2) name:fib args:["x"]
:00000 #0 = L0 < 3:i16
:00001 condbr #0 =>:00008
:00002 #0 = L0 - 1:i16
:00003 #0 = call fib(#0; 1)
:00004 #1 = L0 - 2:i16
:00005 #1 = call fib(#1; 1)
:00006 #0 = #0 + #1
:00007 br =>:00009
:00008 #0 = 1
:00009 ret #0
------------------------------------
```
### JIT-compiled assembly
```
   0:   55                      push   rbp
   1:   48 89 e5                mov    rbp,rsp
   4:   48 81 ec 10 00 00 00    sub    rsp,0x10
   b:   48 c7 45 f8 51 00 00    mov    QWORD PTR [rbp-0x8],0x51
  12:   00 
  13:   48 8b 45 f8             mov    rax,QWORD PTR [rbp-0x8]
  17:   48 89 44 24 e8          mov    QWORD PTR [rsp-0x18],rax
  1c:   e8 0d 00 00 00          call   0x2e
  21:   48 89 45 f8             mov    QWORD PTR [rbp-0x8],rax
  25:   48 8b 45 f8             mov    rax,QWORD PTR [rbp-0x8]
  29:   48 89 ec                mov    rsp,rbp
  2c:   5d                      pop    rbp
  2d:   c3                      ret    
  2e:   55                      push   rbp
  2f:   48 89 e5                mov    rbp,rsp
  32:   48 81 ec 20 00 00 00    sub    rsp,0x20
  39:   48 8b 7d f8             mov    rdi,QWORD PTR [rbp-0x8]
  3d:   48 c7 c6 03 00 00 00    mov    rsi,0x3
  44:   48 b8 30 be b8 91 f9    movabs rax,0x55f991b8be30
  4b:   55 00 00 
  4e:   ff d0                   call   rax
  50:   48 89 45 f0             mov    QWORD PTR [rbp-0x10],rax
  54:   48 81 7d f0 14 00 00    cmp    QWORD PTR [rbp-0x10],0x14
  5b:   00 
  5c:   0f 85 e5 00 00 00       jne    0x147
  62:   48 8b 7d f8             mov    rdi,QWORD PTR [rbp-0x8]
  66:   48 c7 c6 01 00 00 00    mov    rsi,0x1
  6d:   48 89 f8                mov    rax,rdi
  70:   48 81 e0 01 00 00 00    and    rax,0x1
  77:   0f 84 0e 00 00 00       je     0x8b
  7d:   48 d1 e6                shl    rsi,1
  80:   48 29 f7                sub    rdi,rsi
  83:   48 89 f8                mov    rax,rdi
  86:   e9 0c 00 00 00          jmp    0x97
  8b:   48 b8 b0 9f b8 91 f9    movabs rax,0x55f991b89fb0
  92:   55 00 00 
  95:   ff d0                   call   rax
  97:   48 89 45 f0             mov    QWORD PTR [rbp-0x10],rax
  9b:   48 8b 45 f0             mov    rax,QWORD PTR [rbp-0x10]
  9f:   48 89 44 24 e8          mov    QWORD PTR [rsp-0x18],rax
  a4:   e8 85 ff ff ff          call   0x2e
  a9:   48 89 45 f0             mov    QWORD PTR [rbp-0x10],rax
  ad:   48 8b 7d f8             mov    rdi,QWORD PTR [rbp-0x8]
  b1:   48 c7 c6 02 00 00 00    mov    rsi,0x2
  b8:   48 89 f8                mov    rax,rdi
  bb:   48 81 e0 01 00 00 00    and    rax,0x1
  c2:   0f 84 0e 00 00 00       je     0xd6
  c8:   48 d1 e6                shl    rsi,1
  cb:   48 29 f7                sub    rdi,rsi
  ce:   48 89 f8                mov    rax,rdi
  d1:   e9 0c 00 00 00          jmp    0xe2
  d6:   48 b8 b0 9f b8 91 f9    movabs rax,0x55f991b89fb0
  dd:   55 00 00 
  e0:   ff d0                   call   rax
  e2:   48 89 45 e8             mov    QWORD PTR [rbp-0x18],rax
  e6:   48 8b 45 e8             mov    rax,QWORD PTR [rbp-0x18]
  ea:   48 89 44 24 e8          mov    QWORD PTR [rsp-0x18],rax
  ef:   e8 3a ff ff ff          call   0x2e
  f4:   48 89 45 e8             mov    QWORD PTR [rbp-0x18],rax
  f8:   48 8b 7d f0             mov    rdi,QWORD PTR [rbp-0x10]
  fc:   48 8b 75 e8             mov    rsi,QWORD PTR [rbp-0x18]
 100:   48 89 f8                mov    rax,rdi
 103:   48 81 e0 01 00 00 00    and    rax,0x1
 10a:   0f 84 22 00 00 00       je     0x132
 110:   48 89 f0                mov    rax,rsi
 113:   48 81 e0 01 00 00 00    and    rax,0x1
 11a:   0f 84 12 00 00 00       je     0x132
 120:   48 81 ef 01 00 00 00    sub    rdi,0x1
 127:   48 01 f7                add    rdi,rsi
 12a:   48 89 f8                mov    rax,rdi
 12d:   e9 0c 00 00 00          jmp    0x13e
 132:   48 b8 60 91 b8 91 f9    movabs rax,0x55f991b89160
 139:   55 00 00 
 13c:   ff d0                   call   rax
 13e:   48 89 45 f0             mov    QWORD PTR [rbp-0x10],rax
 142:   e9 08 00 00 00          jmp    0x14f
 147:   48 c7 45 f0 03 00 00    mov    QWORD PTR [rbp-0x10],0x3
 14e:   00 
 14f:   48 8b 45 f0             mov    rax,QWORD PTR [rbp-0x10]
 153:   48 89 ec                mov    rsp,rbp
 156:   5d                      pop    rbp
 157:   c3                      ret    
```