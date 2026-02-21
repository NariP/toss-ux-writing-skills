# Agent Skills

AI 코딩 에이전트를 위한 UX 라이팅 스킬 모음입니다.

## 포함된 스킬

### toss-ux-writing

토스의 [UX 라이팅 가이드](https://developers-apps-in-toss.toss.im/design/ux-writing.html) 기반 스킬

**핵심 철학**: 제품 문구를 일관되고 친근하게 작성하기

5가지 핵심 원칙:

- **해요체** - 모든 문구는 해요체로 통일
- **능동적 말하기** - '됐어요' → '했어요', 수동형을 능동형으로
- **긍정적 말하기** - '없어요' → '있어요', 에러 메시지도 긍정적으로
- **캐주얼한 경어** - '~시', '께' 등 과도한 경어 제거
- **명사 조합 회피** - 한자어 명사 나열을 동사로 풀어쓰기

## 설치

```bash
npx skills add NariP/toss-ux-writing-skills
```

특정 스킬만 설치:

```bash
npx skills add NariP/toss-ux-writing-skills --skill toss-ux-writing
```

Claude Code 글로벌 설치:

```bash
npx skills add NariP/toss-ux-writing-skills --skill toss-ux-writing -g -a claude-code
```

## 사용법

- **자동 활성화**: UX 문구 작성, 에러 메시지 작성 시 자동 적용
- **명시적 호출**: `/toss-ux-writing` 커맨드로 호출

## 라이선스

[MIT License](./LICENSE)

## 참고

- [Toss UX Writing Guide](https://developers-apps-in-toss.toss.im/design/ux-writing.html)
- [Agent Skills Specification](https://agentskills.io)
