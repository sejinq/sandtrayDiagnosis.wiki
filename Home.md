# prolog 지식베이스



- **객체**  arrayState(허용된 값).

내담자가 꾸민 모래상자의 전체적인 배열 상태를 나타냄

텅빈 empty ,병렬 row : 우울 성향 depression

사람없음 no_one ,무질서 disordered : 산만 성향 inattention

막힌 blocked ,적대적 hostile : 공격 성향 aggression

| 허용된  값          |                   |                 |
| --------------- | ----------------- | --------------- |
| 텅빈 empty        | 병렬 row            | 사람없음 no_one     |
| 막힌 blocked      | 적대적  hostile      | 무질서  disordered |
| 텅빈+병렬           | 텅빈+사람없음           | 텅빈+막힌           |
| 텅빈+적대적          | 병렬+사람없음           | 병렬+막힌           |
| 병렬+적대적          | 사람없음+막힌           | 사람없음+적대적        |
| 막힌+적대적          | 텅빈+병렬+사람없음        | 텅빈+병렬+막힌        |
| 텅빈+병렬+적대적       | 텅빈+사람없음+막힌        | 텅빈+사람없음+적대적     |
| 텅빈+막힌+적대적       | 병렬+사람없음+막힌        | 병렬+사람없음+적대적     |
| 병렬+막힌+적대적       | 사람없음+막힌+적대적       | 텅빈+병렬+사람없음+ 막힌  |
| 텅빈+병렬+사람없음 +적대적 | 텅빈+병렬+막힌+적대적      | 텅빈+사람없음+막힌+ 적대적 |
| 병렬+사람없음+막힌+ 적대적 | 텅빈+병렬+사람없음 막힌+적대적 |                 |



- emotionalArrState(arrState(X),Output).

Ouput으로 도출되는 **객체** 의 값 : 위의 arrayState(허용된 값).의 정서적 요소와 매치하여 분류

| 허용된  값                                   |                                          |                                          |
| ---------------------------------------- | ---------------------------------------- | ---------------------------------------- |
| aggression                               | depression                               | inattention                              |
| aggression+aggression                    | depression+depression                    | inattention+inattention                  |
| aggression+depression                    | aggression+inattention                   | depression+inattention                   |
| aggression+aggression+inattention        | aggression+aggression+depression         | aggression+depression+inattention        |
| aggression+depression+depression         | inattention+depression+depression        | depression+depression+aggression+inattention |
| depression+aggression+aggression+inattention | depression+depression+aggression+aggression |                                          |



- arrWorldType(X2,Output) : X2에 emotionalArrState(arrState(X),Output)의 Output값이 들어오고 그에 따른 분류

| 허용된  값                                   |                                          |                                          |
| ---------------------------------------- | ---------------------------------------- | ---------------------------------------- |
| single_inattention  : inattention한 세상만 표현 | single_aggression  : aggression적인 세상만 표현 | single_depression  : depression, 내성적인 세상만 표현 |
| complex_ALL  : 모든  세상이 다 표현              | complex_inattention_aggression  : inattention한 세상과 aggression적인 세상이 표현 | complex_depression_inattention  : inattention한 세상과 depression, 내성적인 세상이 표현 |
| complex_depression_aggression  : aggression적인 세상과 depression, 내성적인 세상이 표현 |                                          |                                          |



- **객체**  figType(허용된값).

내담자가 꾸민 모래상자 안의 피규어들의 조합을 의미(여기 나타나 있는 종류는 직접적으로 정서 표현에 관여하는 피규어의 종류로 한정)

입력 시 개수에 따른 가중치를 부여한다. 피규어 조합

0 – 없음

1 – 기준보다적음

2 - 기준보다많음

| 허용된  값            |                   |                   |
| ----------------- | ----------------- | ----------------- |
| 사람0+포식자0+피식자0+탈것0 | 사람0+포식자0+피식자0+탈것1 | 사람0+포식자0+피식자0+탈것2 |
| 사람0+포식자0+피식자1+탈것0 | 사람0+포식자0+피식자1+탈것1 | 사람0+포식자0+피식자1+탈것2 |
| 사람0+포식자0+피식자2+탈것0 | 사람0+포식자0+피식자2+탈것1 | 사람0+포식자0+피식자2+탈것2 |
| 사람0+포식자1+피식자0+탈것0 | 사람0+포식자1+피식자0+탈것1 | 사람0+포식자1+피식자0+탈것2 |
| 사람0+포식자1+피식자1+탈것0 | 사람0+포식자1+피식자1+탈것1 | 사람0+포식자1+피식자1+탈것2 |
| 사람0+포식자1+피식자2+탈것0 | 사람0+포식자1+피식자2+탈것1 | 사람0+포식자1+피식자2+탈것2 |
| 사람0+포식자2+피식자0+탈것0 | 사람0+포식자2+피식자0+탈것1 | 사람0+포식자2+피식자0+탈것2 |
| 사람0+포식자2+피식자1+탈것0 | 사람0+포식자2+피식자1+탈것1 | 사람0+포식자2+피식자1+탈것2 |
| 사람0+포식자2+피식자2+탈것0 | 사람0+포식자2+피식자2+탈것1 | 사람0+포식자2+피식자2+탈것2 |
| 사람1+포식자0+피식자0+탈것0 | 사람1+포식자0+피식자0+탈것1 | 사람1+포식자0+피식자0+탈것2 |
| 사람1+포식자0+피식자1+탈것0 | 사람1+포식자0+피식자1+탈것1 | 사람1+포식자0+피식자1+탈것2 |
| 사람1+포식자0+피식자2+탈것0 | 사람1+포식자0+피식자2+탈것1 | 사람1+포식자0+피식자2+탈것2 |
| 사람1+포식자1+피식자0+탈것0 | 사람1+포식자1+피식자0+탈것1 | 사람1+포식자1+피식자0+탈것2 |
| 사람1+포식자1+피식자1+탈것0 | 사람1+포식자1+피식자1+탈것1 | 사람1+포식자1+피식자1+탈것2 |
| 사람1+포식자1+피식자2+탈것0 | 사람1+포식자1+피식자2+탈것1 | 사람1+포식자1+피식자2+탈것2 |
| 사람1+포식자2+피식자0+탈것0 | 사람1+포식자2+피식자0+탈것1 | 사람1+포식자2+피식자0+탈것2 |
| 사람1+포식자2+피식자1+탈것0 | 사람1+포식자2+피식자1+탈것1 | 사람1+포식자2+피식자1+탈것2 |
| 사람1+포식자2+피식자2+탈것0 | 사람1+포식자2+피식자2+탈것1 | 사람1+포식자2+피식자2+탈것2 |
| 사람2+포식자0+피식자0+탈것0 | 사람2+포식자0+피식자0+탈것1 | 사람2+포식자0+피식자0+탈것2 |
| 사람2+포식자0+피식자1+탈것0 | 사람2+포식자0+피식자1+탈것1 | 사람2+포식자0+피식자1+탈것2 |
| 사람2+포식자0+피식자2+탈것0 | 사람2+포식자0+피식자2+탈것1 | 사람2+포식자0+피식자2+탈것2 |
| 사람2+포식자1+피식자0+탈것0 | 사람2+포식자1+피식자0+탈것1 | 사람2+포식자1+피식자0+탈것2 |
| 사람2+포식자1+피식자1+탈것0 | 사람2+포식자1+피식자1+탈것1 | 사람2+포식자1+피식자1+탈것2 |
| 사람2+포식자1+피식자2+탈것0 | 사람2+포식자1+피식자2+탈것1 | 사람2+포식자1+피식자2+탈것2 |
| 사람2+포식자2+피식자0+탈것0 | 사람2+포식자2+피식자0+탈것1 | 사람2+포식자2+피식자0+탈것2 |
| 사람2+포식자2+피식자1+탈것0 | 사람2+포식자2+피식자1+탈것1 | 사람2+포식자2+피식자1+탈것2 |
| 사람2+포식자2+피식자2+탈것0 | 사람2+포식자2+피식자2+탈것1 | 사람2+포식자2+피식자2+탈것2 |



- emotionalFigType(Y1, Output)

사람 : meaningless, 포식자 : aggression, 피식자 : depression, 탈 것 : inattention 으로 매칭하여 분류된 Output도출

| 허용된  값                                   |                                          |                                          |
| ---------------------------------------- | ---------------------------------------- | ---------------------------------------- |
| 의미없음 meaningless  aggression0+depression0+inattention0 | single_low_inattention  aggression0+depression0+inattention1 | single_high_inattention  aggression0+depression0+inattention2 |
| single_low_depression  aggression0+depression1+inattention0 | single_high_depression  aggression0+depression2+inattention0 | single_low_aggression  aggression1+depression0+inattention0 |
| single_high_aggression  aggression2+depression0+inattention0 | complex_high_depressionlow_inattention  aggression0+depression2+inattention1 | complex_high_depressioninattentiondepression  aggression0+depression2+inattention2 |
| complex_low_depressionhigh_inattention  aggression0+depression1+inattention2 | complex_low_inattentionlow_aggression  aggression1+depression0+inattention1 | complex_high_inattentionlow_aggression  aggression1+depression0+inattention2 |
| complex_low_depressionlow_aggression  aggression1+depression1+inattention0 | complex_low_depressionlow_inattentionlow_aggression  aggression1+depression1+inattention1 | complex_low_depressionhigh_inattentionlow_aggression  aggression1+depression1+inattention2 |
| complex_high_depressionlow_aggression  aggression1+depression2+inattention0 | complex_high_depressionlow_inattentionlow_aggression  aggression1+depression2+inattention1 | complex_high_depressionhigh_inattentionlow_aggression  aggression1+depression2+inattention2 |
| complex_low_depressionlow_inattention  aggression0+depression1+inattention1 | complex_low_inattentionhigh_aggression  aggression2+depression0+inattention1 | complex_high_inattentionhigh_aggression  aggression2+depression0+inattention2 |
| complex_low_depressionhigh_aggression  aggression2+depression1+inattention0 | complex_low_depressionlow_inattentionhigh_aggression  aggression2+depression1+inattention1 | complex_low_depressionhigh_inattentionhigh_aggression  aggression2+depression1+inattention2 |
| complex_high_depressionhigh_aggression  aggression2+depression2+inattention0 | complex_high_depressionlow_inattentionhigh_aggression  aggression2+depression2+inattention1 | complex_high_depressionhigh_inattentionhigh_aggression  aggression2+depression2+inattention2 |



# Prolog Rule

rule1 ~  rule51까지 생성



rule의 일부

>규칙 1
>
>IF 배열상태는 텅 빈이다
>
>OR 배열상태는 row이다
>
>THEN 표현된 세상은 depression이다
>
>규칙 2
>
>IF 배열상태는 disordered이다
>
>OR 배열상태는 people이없는이다
>
>THEN 표현된 세상은 inattention이다  
>
>규칙 3
>
>IF 배열상태는 blocked이다
>
>OR 배열상태는 hostile이다
>
>THEN 표현된 세상은 aggression이다
>
>......
>
>규칙 19
>
>IF 표현된 세상은 inattention이다
>
>OR 표현된 세상은 inattention+inattention이다
>
>THEN 표현 세상 타입은 single_inattention이다
>
>규칙 20
>
>IF 표현된 세상은 aggression이다
>
>OR 표현된 세상은 aggression+aggression이다
>
>THEN 표현 세상 타입은 single_aggression이다
>
>규칙 21
>
>IF 표현된 세상은 depression+inattention+aggression이다
>
>OR 표현된 세상은 depression+depression+inattention+aggression이다
>
>OR 표현된 세상은 depression+inattention+aggression+aggression이다
>
>THEN 표현 세상 타입은 complex_ALL이다
>
>....
>
>규칙 49
>
>IF 피규어 조합은 people0+predator2+prey1+vehicle2이다
>
>OR 피규어 조합은 people1+predator2+prey1+vehicle2이다
>
>OR 피규어 조합은 people2+predator2+prey1+vehicle2이다
>
>THEN 표현 피규어 타입은 complex_high_aggression_low_depression_high_inattention이다
>
>규칙 50
>
>IF 피규어 조합은 people0+predator1+prey2+vehicle2이다
>
>OR 피규어 조합은 people1+predator1+prey2+vehicle2이다
>
>OR 피규어 조합은 people2+predator1+prey2+vehicle2이다
>
>THEN 표현 피규어 타입은 complex_low_aggression_high_depression_high_inattention이다
>
>규칙 51
>
>IF 피규어 조합은 people0+predator2+prey2+vehicle2이다
>
>OR 피규어 조합은 people1+predator2+prey2+vehicle2이다
>
>OR 피규어 조합은 people2+predator2+prey2+vehicle2이다
>
>THEN 표현 피규어 타입은 complex_high_aggression_high_depression_high_inattention이다



