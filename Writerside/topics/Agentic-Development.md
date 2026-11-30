# Agentic Development에 대한 생각

> AI 에이전트가 개발자의 목표를 달성하기 위해 스스로 계획을 세우고, 코드를 작성·실행·테스트·디버깅하는 전 과정을 자율적으로 반복 수행하는 소프트웨어 개발 방식입니다.

## 라인 단위 리뷰에서 시작했습니다

처음에는 저와 구성원들이 AI로 작성한 모든 코드를 라인 단위로 리뷰하려고 했습니다. AI를 신뢰할 수 없었기 때문입니다.

하지만 AI는 엄청난 양의 코드를 작성합니다. 라인 단위 검증은 점점 어려워졌고, 고민도 커졌습니다.

## 리더로 일한 경험이 답을 주었습니다

그러다 본부장이 된 뒤로는 구성원들의 코드를 라인 단위로 검수하지 않았다는 것이 생각났습니다. 중요한 코드만 보았고, 그것도 이해가 안 되면 해당 구성원에게 요청해서 설명을 들었습니다.

## 시나리오로 검증하고, 코드 리뷰는 최소화합니다

이런 고민을 하던 즈음 Dave Farley, Robert C. Martin 등이 Gherkin 시나리오(User Story의 시나리오)로 검증하고 코드 리뷰는 최소화하는 것을 보았습니다. 그래서 [msbaek-tdd](https://github.com/msbaek/msbaek-claude-plugins)에서 이 방식을 시도했습니다.

- 사람은 구현 전에 Gherkin 시나리오로 인수 조건을 합의합니다. 시나리오는 how가 아니라 what을 기술합니다.
- AI는 시나리오를 통과하도록 Kent Beck의 TDD 절차(Red-Green-Refactor)로 구현합니다.
- 검증은 코드를 라인 단위로 읽는 대신, 실행 가능한 시나리오로 행위(behavior)를 확인합니다.
- 코드 품질은 CRAP·DRY·뮤테이션 테스트로 계측하고, 시스템 전반의 구조는 사람이 직접 봅니다.

결과는 매우 만족스러웠고, 이 방식을 취하게 되었습니다.

Robert C. Martin은 「Clean AI: Agentic Discipline」 강의에서 이 방식을 agentic development라고 부릅니다. 시나리오 파일이 source code가 되고, agentic development를 계속하려면 시스템을 기술하는 단일한 사실의 원천(single source of facts)이 필요하다고 말합니다. "Vibe coding is not the same as disciplined agentic development."라는 그의 말도 같은 뜻입니다. 저도 동의하는 용어이고, 앞으로의 개발은 이 방식을 취해야 한다고 생각합니다.

## 라인 단위 검증을 계속 고집할 수 있을까요

초기에 대기업들은 AI에 할루시네이션(hallucination)이 있어서 위험하다며 AI 사용을 제한했습니다. 그런데 경쟁자들이 AI로 성과를 내자 AI 사용을 허용할 수밖에 없었습니다. 그렇다고 할루시네이션이 없어진 것은 아닙니다.

Agentic Development도 마찬가지라고 생각합니다. 라인 단위 검증을 하지 않으면 위험하다고 할 수 있습니다. 하지만 라인 단위 검증 때문에 사람이 병목이 되고, 생산성이 떨어져 경쟁자들에게 뒤처질 때도 라인 단위 검증을 고집할 수 있을까요? 그럴 수 없다는 것은 이미 검증되었다고 생각합니다.

## AI는 모든 것을 증폭합니다

다만 AI는 좋은 것이든 나쁜 것이든 모든 것을 증폭합니다. 그래서 좋은 것을 쌓을 수 있는 사람의 역량, 즉 엔지니어링 역량이 더 중요해졌습니다.

요즘은 CEO가 주말에 vibe coding으로 반짝이는 멋진 것을 만들 수 있는 세상입니다. 하지만 Fred Brooks가 『맨먼스 미신(The Mythical Man-Month)』 1장 「The Tar Pit」에서 구분한 네 가지를 생각하면 이야기가 달라집니다.

| 구분 | 의미 | 비용 |
| --- | --- | --- |
| 프로그램(program) | 개발한 사람이 개발한 장비에서 실행 가능 | ×1 |
| 프로그래밍 제품(programming product) | 누구든 실행·테스트·보수·확장 가능. 일반화, 테스팅, 문서화 등을 통해 | ×3 |
| 프로그래밍 시스템(programming system) | 인터페이스 준수, 자원 예산 준수, 통합 테스트 | ×3 |
| 프로그래밍 시스템 제품(programming system product) | 진정 가치 있는 제품. 대부분의 시스템 프로그래밍 노력이 의도하는 결과물 | ×9 |

AI는 프로그램을 매우 싸게 만들었습니다. 하지만 비즈니스에 필요한 것은 여전히 프로그래밍 시스템 제품입니다.

프로그램을 만들어서 비즈니스 가능성을 보였더라도, 지속 가능하지 않으면 플랫폼 역량이 뛰어난 다른 조직에 아이디어를 제공한 꼴만 됩니다. 그들은 늦게 시작해도 엔지니어링 역량과 플랫폼을 통해 서비스를 구현하고 지속 가능하게 만들어 경쟁력을 높일 것입니다.

결국 AI 시대에도 훌륭한 엔지니어가 필요합니다.

## 참고

- [msbaek-tdd](https://github.com/msbaek/msbaek-claude-plugins) · [워크플로우 지도](https://msbaek.github.io/talk-visuals/msbaek-tdd-workflow/)
- Robert C. Martin, [Clean AI: Agentic Discipline](https://learning.oreilly.com/videos/clean-ai-agentic/9780135968819/) (O'Reilly)
- Frederick P. Brooks Jr., 『The Mythical Man-Month』, 1장 「The Tar Pit」
