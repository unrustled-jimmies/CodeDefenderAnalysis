```
00400126        void* r14 = arg12
00400175        *(r14 - -0xcafeba80) = 0x7ffdad3c75a5
0040017e        *(r14 - -0xcafeba78) = arg4
00400187        *(r14 - -0xcafeba70) = arg6
00400190        *(r14 - -0xcafeba68) = arg7
00400199        *(r14 - -0xcafeba60) = arg5
004001a2        *(r14 - -0xcafeba58) = arg8
004001ab        *(r14 - -0xcafeba50) = arg9
004001b4        *(r14 - -0xcafeba48) = arg10
004001bd        *(r14 - -0xcafeba40) = arg11
004001c6        __builtin_memset(dest: r14 - -0xcafeb9e8, ch: 0, count: 0x50)
00400223        uint64_t r10_1 = zx.q(*(r14 + sx.q(*(r14 + 0x3c)) + 0x88))
00400230        *(r14 - -0xcafeba90) = r10_1
00400239        *(r14 - -0xcafeba8c) = 0
00400241        int32_t rax_2 = *(r14 + r10_1 + 0x18)
00400248        int32_t rdx_2 = neg.d(rax_2)
00400251        int32_t r9_1 = sx.d(rdx_2.b)
00400251        
0040025f        if (r9_1 u>> 0x18 u<= rdx_2 u>> 0x18)
0040025f            r9_1 = rdx_2
0040025f        
00400269        if (((r9_1 & rdx_2) | rax_2) s< 0)
0040026f            void* rcx_1 = 0xcafeba90 + r14
00400277            int32_t* rdi_1 = 0xcafeba8c + r14
00400285            char* r8_3 = 0xcafeb9d8 + r14
0040028d            uint64_t* rcx_2 = 0xcafeba98 + r14
00400296            int64_t* r11_3 = 0xcafeb9d0 + r14
0040029f            char* r15_1 = 0xcafeb9c8 + r14
004002a8            int16_t* r12_1 = 0xcafeb9ca + r14
004002b0            int32_t* rax_3 = 0xcafeba88 + r14
004002bb            int32_t rdx_3 = 0
004002df            uint64_t* var_a0_1 = rcx_2
004002e4            uint64_t var_a8_1 = r10_1
004002e9            char* var_88_1 = r8_3
004002fd        label_4002fd:
004002fd            int64_t rdx_4 = sx.q(rdx_3)
00400309            uint64_t rax_5 = zx.q(*(zx.q(*(r14 + r10_1 + 0x20)) + r14 + (rdx_4 << 2)))
0040030c            *r8_3 = 0
00400310            *rcx_2 = rax_5
00400316            *r11_3 = 0x7ffdad3c6a06
0040031c            *r12_1 = 0
00400326            *r15_1 = 0
0040032f            void* rax_6 = rax_5 + r14
0040033a            int32_t rdx_6 = 0
0040033a            
00400348            while (true)
00400348                *rax_3 = rdx_6
0040034a                int64_t r8_4 = sx.q(rdx_6)
0040034d                void* r11_4 = r14
00400350                int32_t rax_8 = sx.d(*(r14 + r8_4))
00400361                int32_t rdi_2 = sx.d(*(rax_6 + r8_4))
00400369                int32_t r8_6 = rax_8 - rdi_2
0040036f                int32_t rcx_5 = neg.d(r8_6)
00400371                int32_t r8_7 = r8_6 | rcx_5
00400371                
00400385                if (rcx_5 u>> 0x18 u> r8_7 u>> 0x18)
00400385                    r8_7 = rcx_5
00400385                
00400389                uint64_t r8_8 = zx.q(r8_7 s>> 0x1f)
0040038d                int64_t rcx_6 = sx.q(r8_8.d)
0040039b                int64_t r10_5 = rcx_6 & 0x7ffdad3c63b0
004003a1                uint64_t r14_4 = zx.q(rcx_6.d) & 0xad3c63b0
004003a1                
004003ab                if (rcx_6.d u< r10_5.d)
004003ab                    r14_4 = r8_8
004003ab                
004003c3                uint64_t r8_9 = r8_8 << 0x20
004003c3                
004003cd                if (rcx_6.d u>= (r10_5 u>> 0x20).d)
004003cd                    r8_9 = rcx_6 & 0x7ffd00000000
004003cd                
004003df                if (((not.q(rcx_6) & 0x7ffdad3c6b93) | r14_4 | r8_9) == 0x7ffdad3c63b0)
0040041e                    *rdi_1 = rdx_3 + 1
00400420                    r14 = r11_4
00400428                    int32_t rcx_12 = *(r11_4 + var_a8_1 + 0x18)
00400441                    int32_t r9_8 = (rdx_3 + 1 - rcx_12) & (rcx_12 | (0xfffffffe - rdx_3))
0040044b                    int32_t r10_7 = sx.d(r9_8.b)
0040044b                    
00400459                    if (r10_7 u>> 0x18 u<= r9_8 u>> 0x18)
00400459                        r10_7 = r9_8
00400459                    
00400462                    bool cond:0_1 = ((r10_7 & r9_8) | ((0xfffffffe - rdx_3) & rcx_12)) s< 0
00400465                    r10_1 = var_a8_1
00400468                    rcx_2 = var_a0_1
0040046d                    r8_3 = var_88_1
0040047a                    rdx_3 += 1
0040047a                    
00400483                    if (cond:0_1)
00400483                        goto label_4002fd
00400483                    
⚠️004004a5                    0x7ffdad3c75a5(zx.q(rdi_2), rax_5, arg8, arg9, r14)
004004a7                    goto label_4004e8
004004a7                
004003e6                if (rax_8.b == 0)
004004a9                    r14 = r11_4
⚠️004004e5                    0x7ffdad3c75a5(
004004e5                        zx.q(*(zx.q(*(r11_4 + var_a8_1 + 0x1c)) + r11_4 + (
004004e5                            zx.q(*(zx.q(*(r11_4 + var_a8_1 + 0x24)) + r11_4 + (rdx_4 << 1)))
004004e5                            << 2))), 
004004e5                        rdx_4, arg8, arg9, r11_4)
004004e8                label_4004e8:
004004e8                    void* var_b8_3 = r14
004004f2                    (*rcx_1)()
004004f4                    void* var_b8_4 = r14
004004fe                    (*var_a0_1)()
00400500                    void* var_b8_5 = r14
0040050a                    (*(r14 - -0xcafebaa0))()
0040050a                    break
0040050a                
004003f3                *r11_3 = 0x7ffdad3c684c
004003f6                *r12_1 = 0x8ca5
004003fc                *r15_1 = 0x80
00400401                rdx_6 += 1
00400403                r14 = r11_4
00400403        
00400523        return 0
```