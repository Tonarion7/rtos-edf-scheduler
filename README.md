# EDF 스케줄러 (시스템 소프트웨어 과제 3)

제공된 RM 스케줄러(`rm_sched_hw.c`)를 EDF(Earliest Deadline First)로 고친 코드입니다.

| 파일 | 태스크 집합 (주기/실행시간) | U |
|---|---|---|
| `hw3_EDF_setA.c` | 14/3, 17/3, 20/4, 24/5 (RM에서는 틱 24에 miss가 나던 집합) | ≈ 0.799 |
| `hw3_EDF_setB.c` | 4/1, 8/2, 16/4, 32/7 (RM에서도 miss가 없던 집합) | 0.96875 |
| `hw3_EDF_setC.c` | 7/1, 9/4, 11/2, 13/3 (주기가 서로 배수 관계 아님) | ≈ 0.9999 |

세 파일은 `main`의 `create_task` 네 줄만 다르고, 스케줄러 코드는 같습니다.

## 실행 방법
1. https://cpulator.01xz.net/?sys=rv32-de10-lite 를 엽니다.
2. Editor의 Language를 C로 바꾸고 파일 하나의 내용 전체를 붙여 넣습니다.
3. Settings의 Debugging Checks에서 다음 다섯 항목의 체크를 끕니다.
   Interrupt clobbered sp, ra, or bad return / Interrupt clobbered a register /
   Interrupt handler executed too long / Interrupt nesting too deep /
   Memory access to unallocated stack space
4. Compile and Load (F5) → Continue (F3)

## 바꾼 곳 (`/* [과제 3] EDF: 여기를 수정 */` 네 곳)
- `tcb_t`: `deadline` 필드 추가 (지금 하는 job의 절대 deadline, 틱 번호)
- `create_task`: 첫 deadline = 주기 (모든 태스크가 틱 0에 release)
- `release_tasks`: release될 때 deadline = tick_count + period
- `higher_prio`: deadline이 이른 태스크가 우선. 같으면 기존 RM 규칙(주기 → 실행시간 → 번호)
