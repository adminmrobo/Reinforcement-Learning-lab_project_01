**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 잘 못들었습니다... 불완전한 텍스트 명령을 극복하는 로봇의 강화학습 및 베이지안 추론

> 겸손한 로봇 연구실 · [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) 발표 해설 (2026-02-28 오후 세션 3, [발표 일정](https://songys.github.io/2026Langcon/schedule.html))

불완전한 명령(오타 · 흐린 글자 · 웅얼거림)을 받은 로봇이 억지로 움직이지 않고, 확신이 낮으면 되묻도록 만든 프로젝트를 비전공 독자용 인터랙티브 해설 9장(중챕터 36개)으로 풀었습니다. 박사 · 조수 하루 · 초파리 연구원 · 주판봇이 진행하고, 인턴 시아 · 모아와 미공개 식구 X1~X3이 함께 나옵니다.

- 사이트: https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/
- 분류: www.ahnboat.xyz 카탈로그 › **Articles & Presentations** › **학술대회 발표** › AI·로봇
- 저장소: https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- 함께 보기: [머신러닝 모델 도감](https://adminmrobo.github.io/machine_learning_model_atlas/) · [신경망 구조 도감](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (6-0에서 강화학습과 비교)
- 원자료: 안상선, 「불완전한 명령 보완을 위한 강화학습 모델링 적용 방안」, Langcon 2026 발표 자료 (2026-02-28판)

글 · 안상선 (www.ahnboat.xyz) · (주)M-Robo 대표

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## 목차

| 장 | 파일 | 중챕터 |
|---|---|---|
| 목차 | `index.html` | 3줄 요약 · 등장인물 · 큰 그림 · 목차 |
| 1 왜 겸손한 로봇인가 | `ch1_why.html` | 위험 세 가지 · 하이브리드 전략 · Pi Car X 구조 · 3단계 파이프라인 |
| 2 과정 01 텍스트 지능 | `ch2_text.html` | 데이터 만들기 · 의미 거리와 임계값 0.40 · 사전 + AI 하이브리드 · 정확도 99%의 허상(배신도) |
| 3 과정 02 이미지 지능 | `ch3_image.html` | 글자를 그림으로 · 폰트 데이터셋 · 분류 모델 성적표 |
| 4 과정 03 카메라 지능 | `ch4_camera.html` | 약한·심한 오염 · 혼합 학습과 하락 곡선 · 베이지안 90·70 정책 |
| 5 과정 04 음성 지능 | `ch5_voice.html` | 파형과 스펙트로그램 · 데이터셋 1~3번 · 성적표(48.0%) · 세 감각 융합 |
| 6 보상으로 겸손을 가르치다 | `ch6_rl.html` | 강화학습은 무엇이 다른가(머신러닝·신경망 도감과 비교) · 강화학습 기본(달리는 로봇) · 보상표 두 벌 · 천하제일 지능대회 · 임계값 3D 지도 · 역발상 검증 |
| 7 가상에서 실물로 | `ch7_sim2real.html` | 네 등급 · PyGame 시뮬레이터 · Pi Car X Sim-to-Real · 데이터 흐름 |
| 8 맺음 · 부록 | `ch8_appendix.html` | 쓰임새와 8주 로드맵 · 부록 코드 네 개 · 기술 스택과 재현성 |
| 9 직접 해 보기 · 3D 가상 주자 | `ch9_general.html` | 실습 가이드: 무엇을 학습시키나 · 준비 · 학습 · 영상과 대시보드 · 보상 바꿔 보기 (소스코드 `code/ch9_humanoid/`, 그림·영상은 예상 화면) |

## 폴더

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **code/ 알림** 원본 노트북에 있던 Google API 키는 정리본에서 모두 지웠습니다. 실행하려면 자기 키를 환경 변수 `GOOGLE_API_KEY`로 넣으세요.

## 숫자 표시 원칙

발표 표·그림에서 옮긴 값은 "발표 자료 값", 이 페이지가 만든 실험 값은 "설명용"으로 따로 표시했습니다. 발표 12쪽 요약 그래프(RandomForest 우승 표시)와 최종평가 표(평균 보상 1위 Logistic 0.4)가 다른 점은 6-3에 적었습니다.

코드 실행 기록에서 옮긴 값은 "실제 코드 기준"·"코드 실행"으로 표시했습니다. 발표 그래프(CNN)와 업로드된 코드(MLP)는 모델이 달라 4-2에 따로 그렸고, 시뮬레이터의 등급 경계(실행 0.40 · 등급 85%/60%)와 부정문 실행 사례는 7-1·7-2에 있습니다.

## 저작권

캐릭터 이름·설정·그림의 저작권은 안상선에게 있으며 허락 없이 쓸 수 없습니다.

---

<a id="en"></a>

# I didn't quite catch that... Reinforcement learning and Bayesian inference for robots that overcome incomplete text commands

> Humble Robot Lab · commentary on [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) (2026-02-28 afternoon session 3, [schedule](https://songys.github.io/2026Langcon/schedule.html))

A project in which a robot that receives imperfect commands (typos, blurry characters, mumbling) asks a question when its confidence is low instead of forcing its way ahead, presented as an interactive commentary of 9 chapters (36 minor chapters) for non-specialist readers. The Doctor, assistant Haru, the Fruit Fly Researcher, and AbaBot guide the reader, with Intern Sia, Moa, and the unreleased X1–X3 also appearing.

- Site: https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html
- Category: www.ahnboat.xyz catalog › **Articles & Presentations** › **Conference presentations** › AI·Robotics
- Repository: https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- See also: [Machine learning model atlas](https://adminmrobo.github.io/machine_learning_model_atlas/) · [Neural network atlas](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (compared with reinforcement learning in 6-0)
- Original source: Ahn Sangsun, "Applying reinforcement-learning modeling to complement incomplete commands", Langcon 2026 presentation materials (2026-02-28 edition)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc.

## Language

This series is available in the original Korean and in six foreign-language editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: when you first visit the Korean page, if your browser language is supported, you're moved to that language edition. If you enter through a translated address, it opens as is.
- Append `?lang=en` (or similar) to the address to open it directly in that language.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Chapter | Files | Number |
|---|---|---|
| Contents | `index.html` | Three-line summary · cast · big picture · contents |
| 1 Why a humble robot? | `ch1_why.html` | Three risks · hybrid strategy · Pi Car X structure · 3-stage pipeline |
| 2 Course 01 Text intelligence | `ch2_text.html` | Building data · semantic distance and the 0.40 threshold · dictionary + AI hybrid · the illusion of 99% accuracy (betrayal) |
| 3 Course 02 Image intelligence | `ch3_image.html` | Turning text into images · font dataset · classification model scorecard |
| 4 Course 03 Camera intelligence | `ch4_camera.html` | Weak and heavy contamination · mixed training and the drop curve · Bayesian 90·70 policy |
| 5 Course 04 Voice intelligence | `ch5_voice.html` | Waveforms and spectrograms · datasets 1–3 · scorecard (48.0%) · three-sense fusion |
| 6 Teaching humility with rewards | `ch6_rl.html` | How reinforcement learning is different (compared with the machine-learning and neural-network atlases) · RL basics (the running robot) · two reward tables · the World's No. 1 Intelligence Contest · 3D map of thresholds · reverse-thinking verification |
| 7 From virtual to physical | `ch7_sim2real.html` | Four grades · PyGame simulator · Pi Car X Sim-to-Real · data flow |
| 8 Closing · appendix | `ch8_appendix.html` | Applications and 8-week roadmap · four appendix code files · technology stack and reproducibility |
| 9 Try it yourself · 3D virtual runner | `ch9_general.html` | Practice guide: what to train · preparation · training · videos and dashboard · changing rewards (source code `code/ch9_humanoid/`; images and videos are expected screens) |

## Folders

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **code/ notice** The Google API key that was in the original notebooks has been removed from the cleaned-up version. To run it, set your own key in the environment variable `GOOGLE_API_KEY`.

## Principles for numbers

Values taken from the presentation's tables and figures are labeled "presentation value", and experimental values this page produced are labeled "illustrative" separately. The differences between the presentation's summary graph on slide 12 (RandomForest marked as winner) and the final evaluation table (average reward top: Logistic 0.4) are noted in 6-3.

Values taken from code execution logs are labeled "actual code basis" and "code run". The presentation's graph (CNN) and the uploaded code (MLP) use different models, so they are drawn separately in 4-2; the simulator's grade boundaries (run 0.40 · grade 85%/60%) and examples of negative-sentence execution are in 7-1 and 7-2.

## Copyright

The copyright in the character names, settings, and drawings belongs to Ahn Sangsun and may not be used without permission.

---

<a id="zh"></a>

# 没听清楚……克服不完整文字指令的机器人的强化学习与贝叶斯推断

> 谦逊的机器人实验室 · [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) 发表解说 (2026-02-28 下午场次3，[发表日程](https://songys.github.io/2026Langcon/schedule.html))

本项目将接收到不完整指令（错字 · 模糊的文字 · 含糊的发音）的机器人，设计为不硬行动作，而在把握不足时主动追问，并以面向非专业读者的交互式解说分为9章（36个中章节）呈现。由博士 · 助手小哈 · 果蝇研究员 · 算盘宝主持，实习生西娅 · 茉雅以及未公开的伙伴X1~X3也会登场。

- 网站：https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html
- 分类：www.ahnboat.xyz 目录 › **Articles & Presentations** › **学术会议发表** › AI·机器人
- 仓库：https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- 延伸阅读：[机器学习模型图鉴](https://adminmrobo.github.io/machine_learning_model_atlas/) · [神经网络结构图鉴](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)（在6-0中与强化学习比较）
- 原始资料：安相善，「用于弥补不完整指令的强化学习建模应用方案」，Langcon 2026发表资料（2026-02-28版）

撰稿 · 安相善 (www.ahnboat.xyz) · M-Robo 公司CEO

## 语言

本系列提供韩语原版及6种外语版本。

- 选择方法：在页面最上方菜单的🌐语言选择框或右下角的🌐横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，会切换到对应语言版。若以翻译版地址进入则直接打开。
- 在网址末尾加上`?lang=en`等即可直接以该语言打开。
- 语言版文件名格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## 目录

| 章 | 文件 | 中章节 |
|---|---|---|
| 目录 | `index.html` | 3行摘要 · 登场人物 · 全景图 · 目录 |
| 1 为什么要谦逊的机器人 | `ch1_why.html` | 三种风险 · 混合策略 · Pi Car X结构 · 3步流水线 |
| 2 过程01 文字智能 | `ch2_text.html` | 数据制作 · 语义距离与阈值0.40 · 词典 + AI混合 · 准确率99%的幻象（背叛） |
| 3 过程02 图像智能 | `ch3_image.html` | 把文字变成图像 · 字体数据集 · 分类模型成绩单 |
| 4 过程03 相机智能 | `ch4_camera.html` | 轻度·重度污染 · 混合学习与下降曲线 · 贝叶斯90·70策略 |
| 5 过程04 语音智能 | `ch5_voice.html` | 波形与频谱图 · 数据集1~3号 · 成绩单（48.0%）· 三种感官融合 |
| 6 用奖励教会谦逊 | `ch6_rl.html` | 强化学习有何不同（与机器学习·神经网络图鉴比较）· 强化学习基础（奔跑的机器人）· 两套奖励表 · 天下第一智能大赛 · 阈值3D地图 · 反向验证 |
| 7 从虚拟到实体 | `ch7_sim2real.html` | 四个等级 · PyGame仿真器 · Pi Car X Sim-to-Real · 数据流 |
| 8 结语 · 附录 | `ch8_appendix.html` | 用途与8周路线图 · 附录代码四个 · 技术栈与可复现性 |
| 9 亲自动手 · 3D虚拟跑者 | `ch9_general.html` | 实践指南：学习什么 · 准备 · 学习 · 视频与仪表盘 · 改变奖励（源代码`code/ch9_humanoid/`，图像·视频为预期画面） |

## 文件夹

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **code/ 注意** 原始笔记本中的Google API密钥已全部从整理版中删除。运行时请以环境变量`GOOGLE_API_KEY`填入您自己的密钥。

## 数字标示原则

从发表表格·图中取得的数值标为"发表资料数值"，本页制作的实验数值标为"说明用"。发表第12页摘要图（标示RandomForest获胜）与最终评估表（平均奖励第1名Logistic 0.4）不一致之处已在6-3中说明。

从代码运行记录取得的数值标为"实际代码基准"·"代码运行"。发表图（CNN）与上传代码（MLP）模型不同，因此在4-2中另行绘制；仿真器的等级边界（运行0.40 · 等级85%/60%）与否定句运行案例见7-1·7-2。

## 版权

角色名称、设定与图像的版权归安相善所有，未经许可不得使用。

---

<a id="ja"></a>

# Sorry, I didn't catch that... Reinforcement learning and Bayesian inference for a robot that overcomes incomplete text commands

> 謙虚なロボット研究室 · [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) 発表解説（2026-02-28 午後セッション3、[発表日程](https://songys.github.io/2026Langcon/schedule.html)）

不完全な命令（誤字・かすれた文字・つぶやき）を受けたロボットが、無理に動かず、確信が低ければ聞き返すよう作られたプロジェクトを、非専門の読者向けのインタラクティブ解説9章（中章36項目）で解きほぐしました。博士・助手のハル・ショウジョウバエ研究員・アバボットが進行し、インターンのシア・モアと未公開の仲間X1〜X3も登場します。

- サイト: https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html
- 分類: www.ahnboat.xyz カタログ › **Articles & Presentations** › **学術大会発表** › AI・ロボット
- リポジトリ: https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- あわせて見る: [機械学習モデル図鑑](https://adminmrobo.github.io/machine_learning_model_atlas/) · [ニューラルネットワーク構造図鑑](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)（6-0で強化学習と比較）
- 原資料: アン・サンソン、「不完全な命令を補うための強化学習モデリング適用案」、Langcon 2026 発表資料（2026-02-28版）

執筆 · アン・サンソン（www.ahnboat.xyz）· (株)M-Robo 代表

## 言語

このシリーズは韓国語の原本と外国語版6言語で見ることができます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ったとき、ブラウザの言語が対応言語であればその言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語でそのまま開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## 目次

| 章 | ファイル | 中チャプター |
|---|---|---|
| 目次 | `index.html` | 3行要約 · 登場人物 · 全体像 · 目次 |
| 1 なぜ謙虚なロボットか | `ch1_why.html` | 三つの危険 · ハイブリッド戦略 · Pi Car Xの構造 · 3段階パイプライン |
| 2 過程01 テキスト知能 | `ch2_text.html` | データ作り · 意味距離としきい値0.40 · 辞書 + AIのハイブリッド · 正解率99%の幻（裏切り） |
| 3 過程02 画像知能 | `ch3_image.html` | 文字を絵に · フォントのデータセット · 分類モデルの成績表 |
| 4 過程03 カメラ知能 | `ch4_camera.html` | 弱い・強い汚れ · 混合学習と低下曲線 · ベイズ90・70ポリシー |
| 5 過程04 音声知能 | `ch5_voice.html` | 波形とスペクトログラム · データセット1〜3番 · 成績表（48.0%） · 三感覚の融合 |
| 6 報酬で謙虚さを教える | `ch6_rl.html` | 強化学習は何が違うのか（機械学習・ニューラルネットワーク図鑑と比較） · 強化学習の基本（走るロボット） · 報酬表2種類 · 天下一知能大会 · しきい値の3D地図 · 逆発想の検証 |
| 7 仮想から実機へ | `ch7_sim2real.html` | 4つの等級 · PyGameシミュレーター · Pi Car X Sim-to-Real · データの流れ |
| 8 締めくくり · 付録 | `ch8_appendix.html` | 使い道と8週間のロードマップ · 付録のコード4つ · 技術スタックと再現性 |
| 9 自分で試す · 3D仮想走者 | `ch9_general.html` | 実習ガイド: 何を学習させるか · 準備 · 学習 · 映像とダッシュボード · 報酬を変えてみる（ソースコード `code/ch9_humanoid/`、図・映像は予想画面） |

## フォルダ

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **code/ のお知らせ** 元のノートブックにあったGoogle APIキーは、整理版からすべて削除しました。実行するには自分のキーを環境変数 `GOOGLE_API_KEY` に入れてください。

## 数字表示の原則

発表の表・図から写した値は「発表資料の値」、このページが作った実験の値は「説明用」として別に表示しました。発表12ページの要約グラフ（RandomForestが優勝表示）と最終評価の表（平均報酬1位のLogistic 0.4）が違う点は6-3に書いています。

コード実行の記録から写した値は「実際のコード基準」「コード実行」として表示しました。発表のグラフ（CNN）とアップロードされたコード（MLP）はモデルが違うため4-2に別に描き、シミュレーターの等級の境界（実行0.40・等級85%/60%）と否定文の実行例は7-1・7-2にあります。

## 著作権

キャラクター名・設定・絵の著作権はアン・サンソンにあり、許可なく使用することはできません。

---

<a id="uz"></a>

# Eshitmadim... Toʻliq boʻlmagan matn buyrugʻini yengadigan robotning mustahkamlovchi oʻrganishi va Bayes xulosasi

> Kamtarin robot laboratoriyasi · [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) taqdimot sharhi (2026-02-28 tushdan keyingi 3-sessiya, [taqdimot jadvali](https://songys.github.io/2026Langcon/schedule.html))

To'liq bo'lmagan buyruq (imloviy xato · xira belgi · pichirlash) olgan robot zoʻrlab harakat qilmasligini, ishonchi past boʻlsa soʻrashini koʻrsatuvchi loyiha noutexnik oʻquvchi uchun interaktiv sharhda 9 bob (36 ta kichik bob)da tushuntirilgan. Doktor · yordamchi Haru · Meva pashshasi tadqiqotchisi · AbaBot yetakchilik qiladi; yordamchi Sia · Moa va nashr etilmagan oila a'zolari X1~X3 ham ishtirok etadi.

- Sayt: https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html
- Toifa: www.ahnboat.xyz katalogi › **Articles & Presentations** › **Ilmiy konferensiya taqdimotlari** › AI·robot
- Ombor: https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- Shuningdek koʻring: [Mashinaviy oʻqitish modellari katalogi](https://adminmrobo.github.io/machine_learning_model_atlas/) · [Neyron tarmoq tuzilmalari katalogi](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (6-0 da mustahkamlovchi oʻrganish bilan solishtirilgan)
- Asl maʼlumot: Ahn Sangsun, «Toʻliq boʻlmagan buyruqni toʻldirish uchun mustahkamlovchi oʻrganish modelini qoʻllash», Langcon 2026 taqdimot materiali (2026-02-28 nashri)

Muallif · Ahn Sangsun (www.ahnboat.xyz) · (M-Robo kompaniyasi) rahbari

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet tilidagi variantda koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovchi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda, brauzer tili qoʻllanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda toʻgʻridan ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija

| bob | Fayllar | o‘rta bob |
|---|---|---|
| Mundarija | `index.html` | 3 qatorli xulosa · qahramonlar · katta manzara · mundarija |
| 1 Nega kamtarin robot kerak | `ch1_why.html` | Uch xavf · gibrid strategiya · Pi Car X tuzilmasi · 3 bosqichli quvur |
| 2 Bosqich 01 Matn intellekti | `ch2_text.html` | Maʼlumot yaratish · maʼno masofasi va 0.40 chegarasi · lugʻat + AI gibridi · 99% aniqlikning xayoli (xiyonat) |
| 3 Bosqich 02 Tasvir intellekti | `ch3_image.html` | Harfni rasmga aylantirish · shrift maʼlumotlar toʻplami · tasniflash modeli natijalari |
| 4 Bosqich 03 Kamera intellekti | `ch4_camera.html` | Kuchsiz va kuchli ifloslanish · aralash oʻrganish va pasayish egri chizigʻi · Bayes 90·70 siyosati |
| 5 Bosqich 04 Ovoz intellekti | `ch5_voice.html` | Toʻlqin va spektrogramma · maʼlumot toʻplami 1~3 · natija (48.0%) · uch sezgi birlashmasi |
| 6 Kamtarlikni mukofot bilan oʻrgatish | `ch6_rl.html` | Mustahkamlovchi oʻrganish nimasi bilan farq qiladi (mashinaviy oʻqitish va neyron tarmoq katalogi bilan solishtirish) · asoslari (yuguruvchi robot) · ikki mukofot jadvali · Hammadan aqlli tanlov · chegara 3D xaritasi · teskari tekshiruv |
| 7 Virtualdan realga | `ch7_sim2real.html` | Toʻrt daraja · PyGame simulyatori · Pi Car X Sim-to-Real · maʼlumot oqimi |
| 8 Xulosa · ilova | `ch8_appendix.html` | Qoʻllanish va 8 haftalik yoʻl xaritasi · toʻrtta ilova kodi · texnologik stek va takrorlanuvchanlik |
| 9 Oʻzingiz sinab koʻring · 3D virtual yuguruvchi | `ch9_general.html` | Amaliy qoʻllanma: nimani oʻqitamiz · tayyorgarlik · oʻqitish · video va panel · mukofotni oʻzgartirish (manba kod `code/ch9_humanoid/`, rasm va videolar kutilayotgan ekran) |

## Papka

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **code/ eslatmasi** Asl daftarda boʻlgan Google API kaliti toza nusxadan olib tashlangan. Ishga tushirish uchun oʻz kalitingizni `GOOGLE_API_KEY` muhit oʻzgaruvchisiga qoʻying.

## Raqamlarni belgilash tamoyili

Taqdimot jadvallari va rasmlaridan olingan qiymatlar "taqdimot materialidagi qiymat", bu sahifa tajribalari "tushuntirish uchun" deb alohida belgilangan. Taqdimot 12-sahifasidagi xulosa grafigi (RandomForest gʻolib belgisi) va yakuniy baholash jadvali (oʻrtacha mukofot boʻyicha 1-oʻrin Logistic 0.4) bir-biridan farq qilishi 6-3 da yozilgan.

Kod ishga tushirish yozuvlaridan olingan qiymatlar "haqiqiy kod asosida" va "kod ijrosi" deb belgilangan. Taqdimot grafigi (CNN) va yuklangan kod (MLP) modeli boshqa boʻlgani uchun 4-2 da alohida chizilgan; simulyatorning daraja chegaralari (ijro 0.40 · daraja 85%/60%) va inkor gapli ijro misollari 7-1·7-2 da.

## Mualliflik huquqi

Qahramonlar nomi, sozlamalari va rasmlarining mualliflik huquqi Ahn Sangsunga tegishli va ruxsatsiz ishlatilishi mumkin emas.

---

<a id="ru"></a>

# Не расслышал... Обучение с подкреплением и байесовский вывод для робота, который справляется с неполными текстовыми командами

> Лаборатория скромного робота · Разбор доклада на [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) (2026-02-28, дневная сессия 3, [расписание докладов](https://songys.github.io/2026Langcon/schedule.html))

Цикл из 9 глав (36 подразделов) с интерактивными объяснениями для неспециалистов о роботе, которого неполные команды (опечатки, размытые буквы, невнятная речь) не заставляют действовать наугад, а при низкой уверенности побуждают переспрашивать. Ведут Доктор, ассистент Хару, Исследователь-дрозофила и АбаБот, а также выступают стажёрки Сия и Моа и секретные члены команды X1–X3.

- Сайт: https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html
- Раздел: каталог www.ahnboat.xyz › **Articles & Presentations** › **Доклады на конференциях** › ИИ и роботы
- Репозиторий: https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- Смотрите также: [Атлас моделей машинного обучения](https://adminmrobo.github.io/machine_learning_model_atlas/) · [Атлас структур нейросетей](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (сравнение с обучением с подкреплением в 6-0)
- Первоисточник: Ahn Sangsun, «Применение моделирования на основе обучения с подкреплением для восполнения неполных команд», материалы доклада на Langcon 2026 (редакция от 2026-02-28)

Автор · Ан Сан Сун (www.ahnboat.xyz) · генеральный директор M-Robo

## Язык

Этот цикл доступен на корейском языке и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется переведённая версия. Если открыт адрес перевода, страница открывается как есть.
- Добавив к адресу `?lang=en`, можно сразу открыть нужный язык.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## Оглавление

| Глава | Файлы | подглава |
|---|---|---|
| Оглавление | `index.html` | Три строки · персонажи · общая картина · оглавление |
| 1 Почему скромный робот | `ch1_why.html` | Три риска · гибридная стратегия · структура Pi Car X · конвейер в три этапа |
| 2 Курс 01 Текстовый интеллект | `ch2_text.html` | Создание данных · семантическое расстояние и порог 0,40 · гибрид словарь + ИИ · иллюзия точности 99% (предательство) |
| 3 Курс 02 Визуальный интеллект | `ch3_image.html` | Буквы как картинки · набор шрифтов · отчёт модели классификации |
| 4 Курс 03 Интеллект камеры | `ch4_camera.html` | Слабое и сильное загрязнение · обучение на смеси и кривая падения · байесовская политика 90·70 |
| 5 Курс 04 Голосовой интеллект | `ch5_voice.html` | Волна и спектрограмма · наборы данных 1–3 · отчёт (48,0%) · слияние трёх чувств |
| 6 Учим скромности наградами | `ch6_rl.html` | Чем отличается обучение с подкреплением (сравнение с атласами машинного обучения и нейросетей) · основы обучения с подкреплением (бегущий робот) · две таблицы наград · турнир «Умнейший в мире» · 3D-карта порога · проверка «наоборот» |
| 7 От виртуального к реальному | `ch7_sim2real.html` | Четыре класса · симулятор PyGame · Sim-to-Real Pi Car X · поток данных |
| 8 Заключение · приложения | `ch8_appendix.html` | Применение и 8-недельная дорожная карта · четыре приложения с кодом · технологический стек и воспроизводимость |
| 9 Попробуйте сами · 3D-бегун-виртуал | `ch9_general.html` | Практическое руководство: что обучаем · подготовка · обучение · видео и панель · меняем награды (исходный код `code/ch9_humanoid/`, картинки и видео — ожидаемые экраны) |

## Папка

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **Примечание к code/** Ключ Google API, бывший в исходных ноутбуках, из очищенной версии удалён. Для запуска вставьте свой ключ в переменную окружения `GOOGLE_API_KEY`.

## Принцип обозначения чисел

Значения из таблиц и рисунков доклада отмечены как «значения из материалов доклада», а экспериментальные значения этой страницы — как «для пояснения». Различие между сводным графиком доклада (слайд 12, победитель RandomForest) и итоговой таблицей оценок (средняя награда, 1-е место Logistic 0,4) описано в 6-3.

Значения, взятые из журнала выполнения кода, помечены как «по коду» и «выполнение кода». График доклада (CNN) и загруженный код (MLP) — разные модели, поэтому в 4-2 они нарисованы отдельно. Границы классов симулятора (порог 0,40 · классы 85%/60%) и пример отрицательной формулировки — в 7-1 и 7-2.

## Авторское право

Авторские права на имена персонажей, их описания и изображения принадлежат Ан Сан Суну. Без разрешения их использовать нельзя.

---

<a id="vi"></a>

# Xin lỗi, tôi nghe chưa rõ... Học tăng cường và suy luận Bayes của robot vượt qua lệnh văn bản không hoàn chỉnh

> Phòng thí nghiệm robot khiêm tốn · Giải thích bài trình bày [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) (2026-02-28 phiên chiều 3, [Lịch trình](https://songys.github.io/2026Langcon/schedule.html))

Dự án làm cho robot nhận lệnh không hoàn chỉnh (lỗi chính tả · chữ mờ · lí nhí) không cố di chuyển miễn cưỡng mà hỏi lại khi độ tin cậy thấp, được trình bày qua 9 chương giải thích tương tác (36 mục) dành cho người không chuyên. Tiến sĩ · trợ lý Haru · nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt, cùng thực tập sinh Sia · Moa và các nhân vật X1~X3 chưa công bố.

- Trang: https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html
- Phân loại: danh mục www.ahnboat.xyz › **Articles & Presentations** › **Bài trình bày hội nghị** › AI·Robot
- Kho mã: https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- Xem thêm: [Sách tra mô hình học máy](https://adminmrobo.github.io/machine_learning_model_atlas/) · [Sách tra cấu trúc mạng nơ-ron](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (so sánh học tăng cường ở 6-0)
- Tài liệu gốc: Ahn Sangsun, 「Ứng dụng mô hình hóa học tăng cường để bổ sung lệnh không hoàn chỉnh」, tài liệu trình bày Langcon 2026 (bản 2026-02-28)

Biên soạn · Ahn Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo

## Ngôn ngữ

Chương trình này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là một ngôn ngữ được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## Mục lục

| Chương | Tệp | Mục nhỏ |
|---|---|---|
| Mục lục | `index.html` | Tóm tắt 3 dòng · Nhân vật · Bức tranh tổng thể · Mục lục |
| 1 Vì sao robot phải khiêm tốn | `ch1_why.html` | Ba rủi ro · Chiến lược lai · Cấu trúc Pi Car X · Pipeline 3 bước |
| 2 Khóa 01 Trí tuệ văn bản | `ch2_text.html` | Tạo dữ liệu · Khoảng cách ngữ nghĩa và ngưỡng 0.40 · Lai từ điển + AI · Ảo tưởng độ chính xác 99% (phản bội) |
| 3 Khóa 02 Trí tuệ hình ảnh | `ch3_image.html` | Biến chữ thành hình · Bộ dữ liệu font · Bảng điểm mô hình phân loại |
| 4 Khóa 03 Trí tuệ camera | `ch4_camera.html` | Nhiễm bẩn nhẹ·nặng · Học trộn và đường suy giảm · Chính sách Bayes 90·70 |
| 5 Khóa 04 Trí tuệ âm thanh | `ch5_voice.html` | Sóng âm và phổ · Bộ dữ liệu 1~3 · Bảng điểm (48.0%) · Gộp ba cảm biến |
| 6 Dạy sự khiêm tốn bằng phần thưởng | `ch6_rl.html` | Học tăng cường khác gì (so sánh với sách tra học máy·mạng nơ-ron) · Cơ bản học tăng cường (robot chạy) · Hai bảng phần thưởng · Đại hội trí tuệ thiên hạ đệ nhất · Bản đồ 3D ngưỡng · Kiểm chứng ngược |
| 7 Từ ảo đến thật | `ch7_sim2real.html` | Bốn hạng · Mô phỏng PyGame · Sim-to-Real Pi Car X · Luồng dữ liệu |
| 8 Kết · phụ lục | `ch8_appendix.html` | Ứng dụng và lộ trình 8 tuần · Bốn đoạn mã phụ lục · Ngăn xếp kỹ thuật và khả năng tái lập |
| 9 Tự thử · vận động viên ảo 3D | `ch9_general.html` | Hướng dẫn thực hành: học cái gì · chuẩn bị · huấn luyện · video và bảng điều khiển · thử đổi phần thưởng (mã nguồn `code/ch9_humanoid/`, hình·video là màn hình dự kiến) |

## Thư mục

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **Lưu ý code/** Khóa API Google có trong notebook gốc đã được xóa khỏi bản tổng hợp. Để chạy, hãy đặt khóa của bạn vào biến môi trường `GOOGLE_API_KEY`.

## Nguyên tắc hiển thị số

Giá trị lấy từ bảng và hình của bài trình bày được ghi là "giá trị bài trình bày", còn giá trị thí nghiệm do trang này tạo ra được ghi riêng là "minh họa". Sự khác nhau giữa biểu đồ tóm tắt slide 12 (đánh dấu RandomForest thắng) và bảng đánh giá cuối (phần thưởng trung bình cao nhất Logistic 0.4) được ghi ở 6-3.

Giá trị lấy từ nhật ký chạy mã được ghi là "theo mã thực tế" · "chạy mã". Biểu đồ bài trình bày (CNN) và mã đã tải lên (MLP) khác mô hình nên được vẽ riêng ở 4-2; ngưỡng hạng của mô phỏng (chạy 0.40 · hạng 85%/60%) và các ví dụ phủ định được nêu ở 7-1·7-2.

## Bản quyền

Tên nhân vật, thiết lập và hình vẽ thuộc bản quyền của Ahn Sangsun, không được sử dụng khi chưa có sự cho phép.

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# I didn't quite catch that... Reinforcement learning and Bayesian inference for robots that overcome incomplete text commands

> Humble Robot Lab · commentary on [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) (2026-02-28 afternoon session 3, [schedule](https://songys.github.io/2026Langcon/schedule.html))

A project in which a robot that receives imperfect commands (typos, blurry characters, mumbling) asks a question when its confidence is low instead of forcing its way ahead, presented as an interactive commentary of 9 chapters (36 minor chapters) for non-specialist readers. The Doctor, assistant Haru, the Fruit Fly Researcher, and AbaBot guide the reader, with Intern Sia, Moa, and the unreleased X1–X3 also appearing.

- Site: https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html
- Category: www.ahnboat.xyz catalog › **Articles & Presentations** › **Conference presentations** › AI·Robotics
- Repository: https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- See also: [Machine learning model atlas](https://adminmrobo.github.io/machine_learning_model_atlas/) · [Neural network atlas](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (compared with reinforcement learning in 6-0)
- Original source: Ahn Sangsun, "Applying reinforcement-learning modeling to complement incomplete commands", Langcon 2026 presentation materials (2026-02-28 edition)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc.

## Language

This series is available in the original Korean and in six foreign-language editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: when you first visit the Korean page, if your browser language is supported, you're moved to that language edition. If you enter through a translated address, it opens as is.
- Append `?lang=en` (or similar) to the address to open it directly in that language.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Chapter | Files | Number |
|---|---|---|
| Contents | `index.html` | Three-line summary · cast · big picture · contents |
| 1 Why a humble robot? | `ch1_why.html` | Three risks · hybrid strategy · Pi Car X structure · 3-stage pipeline |
| 2 Course 01 Text intelligence | `ch2_text.html` | Building data · semantic distance and the 0.40 threshold · dictionary + AI hybrid · the illusion of 99% accuracy (betrayal) |
| 3 Course 02 Image intelligence | `ch3_image.html` | Turning text into images · font dataset · classification model scorecard |
| 4 Course 03 Camera intelligence | `ch4_camera.html` | Weak and heavy contamination · mixed training and the drop curve · Bayesian 90·70 policy |
| 5 Course 04 Voice intelligence | `ch5_voice.html` | Waveforms and spectrograms · datasets 1–3 · scorecard (48.0%) · three-sense fusion |
| 6 Teaching humility with rewards | `ch6_rl.html` | How reinforcement learning is different (compared with the machine-learning and neural-network atlases) · RL basics (the running robot) · two reward tables · the World's No. 1 Intelligence Contest · 3D map of thresholds · reverse-thinking verification |
| 7 From virtual to physical | `ch7_sim2real.html` | Four grades · PyGame simulator · Pi Car X Sim-to-Real · data flow |
| 8 Closing · appendix | `ch8_appendix.html` | Applications and 8-week roadmap · four appendix code files · technology stack and reproducibility |
| 9 Try it yourself · 3D virtual runner | `ch9_general.html` | Practice guide: what to train · preparation · training · videos and dashboard · changing rewards (source code `code/ch9_humanoid/`; images and videos are expected screens) |

## Folders

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **code/ notice** The Google API key that was in the original notebooks has been removed from the cleaned-up version. To run it, set your own key in the environment variable `GOOGLE_API_KEY`.

## Principles for numbers

Values taken from the presentation's tables and figures are labeled "presentation value", and experimental values this page produced are labeled "illustrative" separately. The differences between the presentation's summary graph on slide 12 (RandomForest marked as winner) and the final evaluation table (average reward top: Logistic 0.4) are noted in 6-3.

Values taken from code execution logs are labeled "actual code basis" and "code run". The presentation's graph (CNN) and the uploaded code (MLP) use different models, so they are drawn separately in 4-2; the simulator's grade boundaries (run 0.40 · grade 85%/60%) and examples of negative-sentence execution are in 7-1 and 7-2.

## Copyright

The copyright in the character names, settings, and drawings belongs to Ahn Sangsun and may not be used without permission.

---

<a id="en"></a>

# I didn't quite catch that... Reinforcement learning and Bayesian inference for robots that overcome incomplete text commands

> Humble Robot Lab · commentary on [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) (2026-02-28 afternoon session 3, [schedule](https://songys.github.io/2026Langcon/schedule.html))

A project in which a robot that receives imperfect commands (typos, blurry characters, mumbling) asks a question when its confidence is low instead of forcing its way ahead, presented as an interactive commentary of 9 chapters (36 minor chapters) for non-specialist readers. The Doctor, assistant Haru, the Fruit Fly Researcher, and AbaBot guide the reader, with Intern Sia, Moa, and the unreleased X1–X3 also appearing.

- Site: https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html
- Category: www.ahnboat.xyz catalog › **Articles & Presentations** › **Conference presentations** › AI·Robotics
- Repository: https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- See also: [Machine learning model atlas](https://adminmrobo.github.io/machine_learning_model_atlas/) · [Neural network atlas](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (compared with reinforcement learning in 6-0)
- Original source: Ahn Sangsun, "Applying reinforcement-learning modeling to complement incomplete commands", Langcon 2026 presentation materials (2026-02-28 edition)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc.

## Language

This series is available in the original Korean and in six foreign-language editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: when you first visit the Korean page, if your browser language is supported, you're moved to that language edition. If you enter through a translated address, it opens as is.
- Append `?lang=en` (or similar) to the address to open it directly in that language.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Chapter | Files | Number |
|---|---|---|
| Contents | `index.html` | Three-line summary · cast · big picture · contents |
| 1 Why a humble robot? | `ch1_why.html` | Three risks · hybrid strategy · Pi Car X structure · 3-stage pipeline |
| 2 Course 01 Text intelligence | `ch2_text.html` | Building data · semantic distance and the 0.40 threshold · dictionary + AI hybrid · the illusion of 99% accuracy (betrayal) |
| 3 Course 02 Image intelligence | `ch3_image.html` | Turning text into images · font dataset · classification model scorecard |
| 4 Course 03 Camera intelligence | `ch4_camera.html` | Weak and heavy contamination · mixed training and the drop curve · Bayesian 90·70 policy |
| 5 Course 04 Voice intelligence | `ch5_voice.html` | Waveforms and spectrograms · datasets 1–3 · scorecard (48.0%) · three-sense fusion |
| 6 Teaching humility with rewards | `ch6_rl.html` | How reinforcement learning is different (compared with the machine-learning and neural-network atlases) · RL basics (the running robot) · two reward tables · the World's No. 1 Intelligence Contest · 3D map of thresholds · reverse-thinking verification |
| 7 From virtual to physical | `ch7_sim2real.html` | Four grades · PyGame simulator · Pi Car X Sim-to-Real · data flow |
| 8 Closing · appendix | `ch8_appendix.html` | Applications and 8-week roadmap · four appendix code files · technology stack and reproducibility |
| 9 Try it yourself · 3D virtual runner | `ch9_general.html` | Practice guide: what to train · preparation · training · videos and dashboard · changing rewards (source code `code/ch9_humanoid/`; images and videos are expected screens) |

## Folders

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **code/ notice** The Google API key that was in the original notebooks has been removed from the cleaned-up version. To run it, set your own key in the environment variable `GOOGLE_API_KEY`.

## Principles for numbers

Values taken from the presentation's tables and figures are labeled "presentation value", and experimental values this page produced are labeled "illustrative" separately. The differences between the presentation's summary graph on slide 12 (RandomForest marked as winner) and the final evaluation table (average reward top: Logistic 0.4) are noted in 6-3.

Values taken from code execution logs are labeled "actual code basis" and "code run". The presentation's graph (CNN) and the uploaded code (MLP) use different models, so they are drawn separately in 4-2; the simulator's grade boundaries (run 0.40 · grade 85%/60%) and examples of negative-sentence execution are in 7-1 and 7-2.

## Copyright

The copyright in the character names, settings, and drawings belongs to Ahn Sangsun and may not be used without permission.

---

<a id="zh"></a>

# 没听清楚……克服不完整文字指令的机器人的强化学习与贝叶斯推断

> 谦逊的机器人实验室 · [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) 发表解说 (2026-02-28 下午场次3，[发表日程](https://songys.github.io/2026Langcon/schedule.html))

本项目将接收到不完整指令（错字 · 模糊的文字 · 含糊的发音）的机器人，设计为不硬行动作，而在把握不足时主动追问，并以面向非专业读者的交互式解说分为9章（36个中章节）呈现。由博士 · 助手小哈 · 果蝇研究员 · 算盘宝主持，实习生西娅 · 茉雅以及未公开的伙伴X1~X3也会登场。

- 网站：https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html
- 分类：www.ahnboat.xyz 目录 › **Articles & Presentations** › **学术会议发表** › AI·机器人
- 仓库：https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- 延伸阅读：[机器学习模型图鉴](https://adminmrobo.github.io/machine_learning_model_atlas/) · [神经网络结构图鉴](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)（在6-0中与强化学习比较）
- 原始资料：安相善，「用于弥补不完整指令的强化学习建模应用方案」，Langcon 2026发表资料（2026-02-28版）

撰稿 · 安相善 (www.ahnboat.xyz) · M-Robo 公司CEO

## 语言

本系列提供韩语原版及6种外语版本。

- 选择方法：在页面最上方菜单的🌐语言选择框或右下角的🌐横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，会切换到对应语言版。若以翻译版地址进入则直接打开。
- 在网址末尾加上`?lang=en`等即可直接以该语言打开。
- 语言版文件名格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## 目录

| 章 | 文件 | 中章节 |
|---|---|---|
| 目录 | `index.html` | 3行摘要 · 登场人物 · 全景图 · 目录 |
| 1 为什么要谦逊的机器人 | `ch1_why.html` | 三种风险 · 混合策略 · Pi Car X结构 · 3步流水线 |
| 2 过程01 文字智能 | `ch2_text.html` | 数据制作 · 语义距离与阈值0.40 · 词典 + AI混合 · 准确率99%的幻象（背叛） |
| 3 过程02 图像智能 | `ch3_image.html` | 把文字变成图像 · 字体数据集 · 分类模型成绩单 |
| 4 过程03 相机智能 | `ch4_camera.html` | 轻度·重度污染 · 混合学习与下降曲线 · 贝叶斯90·70策略 |
| 5 过程04 语音智能 | `ch5_voice.html` | 波形与频谱图 · 数据集1~3号 · 成绩单（48.0%）· 三种感官融合 |
| 6 用奖励教会谦逊 | `ch6_rl.html` | 强化学习有何不同（与机器学习·神经网络图鉴比较）· 强化学习基础（奔跑的机器人）· 两套奖励表 · 天下第一智能大赛 · 阈值3D地图 · 反向验证 |
| 7 从虚拟到实体 | `ch7_sim2real.html` | 四个等级 · PyGame仿真器 · Pi Car X Sim-to-Real · 数据流 |
| 8 结语 · 附录 | `ch8_appendix.html` | 用途与8周路线图 · 附录代码四个 · 技术栈与可复现性 |
| 9 亲自动手 · 3D虚拟跑者 | `ch9_general.html` | 实践指南：学习什么 · 准备 · 学习 · 视频与仪表盘 · 改变奖励（源代码`code/ch9_humanoid/`，图像·视频为预期画面） |

## 文件夹

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **code/ 注意** 原始笔记本中的Google API密钥已全部从整理版中删除。运行时请以环境变量`GOOGLE_API_KEY`填入您自己的密钥。

## 数字标示原则

从发表表格·图中取得的数值标为"发表资料数值"，本页制作的实验数值标为"说明用"。发表第12页摘要图（标示RandomForest获胜）与最终评估表（平均奖励第1名Logistic 0.4）不一致之处已在6-3中说明。

从代码运行记录取得的数值标为"实际代码基准"·"代码运行"。发表图（CNN）与上传代码（MLP）模型不同，因此在4-2中另行绘制；仿真器的等级边界（运行0.40 · 等级85%/60%）与否定句运行案例见7-1·7-2。

## 版权

角色名称、设定与图像的版权归安相善所有，未经许可不得使用。

---

<a id="ja"></a>

# Sorry, I didn't catch that... Reinforcement learning and Bayesian inference for a robot that overcomes incomplete text commands

> 謙虚なロボット研究室 · [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) 発表解説（2026-02-28 午後セッション3、[発表日程](https://songys.github.io/2026Langcon/schedule.html)）

不完全な命令（誤字・かすれた文字・つぶやき）を受けたロボットが、無理に動かず、確信が低ければ聞き返すよう作られたプロジェクトを、非専門の読者向けのインタラクティブ解説9章（中章36項目）で解きほぐしました。博士・助手のハル・ショウジョウバエ研究員・アバボットが進行し、インターンのシア・モアと未公開の仲間X1〜X3も登場します。

- サイト: https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html
- 分類: www.ahnboat.xyz カタログ › **Articles & Presentations** › **学術大会発表** › AI・ロボット
- リポジトリ: https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- あわせて見る: [機械学習モデル図鑑](https://adminmrobo.github.io/machine_learning_model_atlas/) · [ニューラルネットワーク構造図鑑](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)（6-0で強化学習と比較）
- 原資料: アン・サンソン、「不完全な命令を補うための強化学習モデリング適用案」、Langcon 2026 発表資料（2026-02-28版）

執筆 · アン・サンソン（www.ahnboat.xyz）· (株)M-Robo 代表

## 言語

このシリーズは韓国語の原本と外国語版6言語で見ることができます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ったとき、ブラウザの言語が対応言語であればその言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語でそのまま開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## 目次

| 章 | ファイル | 中チャプター |
|---|---|---|
| 目次 | `index.html` | 3行要約 · 登場人物 · 全体像 · 目次 |
| 1 なぜ謙虚なロボットか | `ch1_why.html` | 三つの危険 · ハイブリッド戦略 · Pi Car Xの構造 · 3段階パイプライン |
| 2 過程01 テキスト知能 | `ch2_text.html` | データ作り · 意味距離としきい値0.40 · 辞書 + AIのハイブリッド · 正解率99%の幻（裏切り） |
| 3 過程02 画像知能 | `ch3_image.html` | 文字を絵に · フォントのデータセット · 分類モデルの成績表 |
| 4 過程03 カメラ知能 | `ch4_camera.html` | 弱い・強い汚れ · 混合学習と低下曲線 · ベイズ90・70ポリシー |
| 5 過程04 音声知能 | `ch5_voice.html` | 波形とスペクトログラム · データセット1〜3番 · 成績表（48.0%） · 三感覚の融合 |
| 6 報酬で謙虚さを教える | `ch6_rl.html` | 強化学習は何が違うのか（機械学習・ニューラルネットワーク図鑑と比較） · 強化学習の基本（走るロボット） · 報酬表2種類 · 天下一知能大会 · しきい値の3D地図 · 逆発想の検証 |
| 7 仮想から実機へ | `ch7_sim2real.html` | 4つの等級 · PyGameシミュレーター · Pi Car X Sim-to-Real · データの流れ |
| 8 締めくくり · 付録 | `ch8_appendix.html` | 使い道と8週間のロードマップ · 付録のコード4つ · 技術スタックと再現性 |
| 9 自分で試す · 3D仮想走者 | `ch9_general.html` | 実習ガイド: 何を学習させるか · 準備 · 学習 · 映像とダッシュボード · 報酬を変えてみる（ソースコード `code/ch9_humanoid/`、図・映像は予想画面） |

## フォルダ

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **code/ のお知らせ** 元のノートブックにあったGoogle APIキーは、整理版からすべて削除しました。実行するには自分のキーを環境変数 `GOOGLE_API_KEY` に入れてください。

## 数字表示の原則

発表の表・図から写した値は「発表資料の値」、このページが作った実験の値は「説明用」として別に表示しました。発表12ページの要約グラフ（RandomForestが優勝表示）と最終評価の表（平均報酬1位のLogistic 0.4）が違う点は6-3に書いています。

コード実行の記録から写した値は「実際のコード基準」「コード実行」として表示しました。発表のグラフ（CNN）とアップロードされたコード（MLP）はモデルが違うため4-2に別に描き、シミュレーターの等級の境界（実行0.40・等級85%/60%）と否定文の実行例は7-1・7-2にあります。

## 著作権

キャラクター名・設定・絵の著作権はアン・サンソンにあり、許可なく使用することはできません。

---

<a id="uz"></a>

# Eshitmadim... Toʻliq boʻlmagan matn buyrugʻini yengadigan robotning mustahkamlovchi oʻrganishi va Bayes xulosasi

> Kamtarin robot laboratoriyasi · [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) taqdimot sharhi (2026-02-28 tushdan keyingi 3-sessiya, [taqdimot jadvali](https://songys.github.io/2026Langcon/schedule.html))

To'liq bo'lmagan buyruq (imloviy xato · xira belgi · pichirlash) olgan robot zoʻrlab harakat qilmasligini, ishonchi past boʻlsa soʻrashini koʻrsatuvchi loyiha noutexnik oʻquvchi uchun interaktiv sharhda 9 bob (36 ta kichik bob)da tushuntirilgan. Doktor · yordamchi Haru · Meva pashshasi tadqiqotchisi · AbaBot yetakchilik qiladi; yordamchi Sia · Moa va nashr etilmagan oila a'zolari X1~X3 ham ishtirok etadi.

- Sayt: https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html
- Toifa: www.ahnboat.xyz katalogi › **Articles & Presentations** › **Ilmiy konferensiya taqdimotlari** › AI·robot
- Ombor: https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- Shuningdek koʻring: [Mashinaviy oʻqitish modellari katalogi](https://adminmrobo.github.io/machine_learning_model_atlas/) · [Neyron tarmoq tuzilmalari katalogi](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (6-0 da mustahkamlovchi oʻrganish bilan solishtirilgan)
- Asl maʼlumot: Ahn Sangsun, «Toʻliq boʻlmagan buyruqni toʻldirish uchun mustahkamlovchi oʻrganish modelini qoʻllash», Langcon 2026 taqdimot materiali (2026-02-28 nashri)

Muallif · Ahn Sangsun (www.ahnboat.xyz) · (M-Robo kompaniyasi) rahbari

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet tilidagi variantda koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovchi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda, brauzer tili qoʻllanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda toʻgʻridan ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija

| bob | Fayllar | o‘rta bob |
|---|---|---|
| Mundarija | `index.html` | 3 qatorli xulosa · qahramonlar · katta manzara · mundarija |
| 1 Nega kamtarin robot kerak | `ch1_why.html` | Uch xavf · gibrid strategiya · Pi Car X tuzilmasi · 3 bosqichli quvur |
| 2 Bosqich 01 Matn intellekti | `ch2_text.html` | Maʼlumot yaratish · maʼno masofasi va 0.40 chegarasi · lugʻat + AI gibridi · 99% aniqlikning xayoli (xiyonat) |
| 3 Bosqich 02 Tasvir intellekti | `ch3_image.html` | Harfni rasmga aylantirish · shrift maʼlumotlar toʻplami · tasniflash modeli natijalari |
| 4 Bosqich 03 Kamera intellekti | `ch4_camera.html` | Kuchsiz va kuchli ifloslanish · aralash oʻrganish va pasayish egri chizigʻi · Bayes 90·70 siyosati |
| 5 Bosqich 04 Ovoz intellekti | `ch5_voice.html` | Toʻlqin va spektrogramma · maʼlumot toʻplami 1~3 · natija (48.0%) · uch sezgi birlashmasi |
| 6 Kamtarlikni mukofot bilan oʻrgatish | `ch6_rl.html` | Mustahkamlovchi oʻrganish nimasi bilan farq qiladi (mashinaviy oʻqitish va neyron tarmoq katalogi bilan solishtirish) · asoslari (yuguruvchi robot) · ikki mukofot jadvali · Hammadan aqlli tanlov · chegara 3D xaritasi · teskari tekshiruv |
| 7 Virtualdan realga | `ch7_sim2real.html` | Toʻrt daraja · PyGame simulyatori · Pi Car X Sim-to-Real · maʼlumot oqimi |
| 8 Xulosa · ilova | `ch8_appendix.html` | Qoʻllanish va 8 haftalik yoʻl xaritasi · toʻrtta ilova kodi · texnologik stek va takrorlanuvchanlik |
| 9 Oʻzingiz sinab koʻring · 3D virtual yuguruvchi | `ch9_general.html` | Amaliy qoʻllanma: nimani oʻqitamiz · tayyorgarlik · oʻqitish · video va panel · mukofotni oʻzgartirish (manba kod `code/ch9_humanoid/`, rasm va videolar kutilayotgan ekran) |

## Papka

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **code/ eslatmasi** Asl daftarda boʻlgan Google API kaliti toza nusxadan olib tashlangan. Ishga tushirish uchun oʻz kalitingizni `GOOGLE_API_KEY` muhit oʻzgaruvchisiga qoʻying.

## Raqamlarni belgilash tamoyili

Taqdimot jadvallari va rasmlaridan olingan qiymatlar "taqdimot materialidagi qiymat", bu sahifa tajribalari "tushuntirish uchun" deb alohida belgilangan. Taqdimot 12-sahifasidagi xulosa grafigi (RandomForest gʻolib belgisi) va yakuniy baholash jadvali (oʻrtacha mukofot boʻyicha 1-oʻrin Logistic 0.4) bir-biridan farq qilishi 6-3 da yozilgan.

Kod ishga tushirish yozuvlaridan olingan qiymatlar "haqiqiy kod asosida" va "kod ijrosi" deb belgilangan. Taqdimot grafigi (CNN) va yuklangan kod (MLP) modeli boshqa boʻlgani uchun 4-2 da alohida chizilgan; simulyatorning daraja chegaralari (ijro 0.40 · daraja 85%/60%) va inkor gapli ijro misollari 7-1·7-2 da.

## Mualliflik huquqi

Qahramonlar nomi, sozlamalari va rasmlarining mualliflik huquqi Ahn Sangsunga tegishli va ruxsatsiz ishlatilishi mumkin emas.

---

<a id="ru"></a>

# Не расслышал... Обучение с подкреплением и байесовский вывод для робота, который справляется с неполными текстовыми командами

> Лаборатория скромного робота · Разбор доклада на [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) (2026-02-28, дневная сессия 3, [расписание докладов](https://songys.github.io/2026Langcon/schedule.html))

Цикл из 9 глав (36 подразделов) с интерактивными объяснениями для неспециалистов о роботе, которого неполные команды (опечатки, размытые буквы, невнятная речь) не заставляют действовать наугад, а при низкой уверенности побуждают переспрашивать. Ведут Доктор, ассистент Хару, Исследователь-дрозофила и АбаБот, а также выступают стажёрки Сия и Моа и секретные члены команды X1–X3.

- Сайт: https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html
- Раздел: каталог www.ahnboat.xyz › **Articles & Presentations** › **Доклады на конференциях** › ИИ и роботы
- Репозиторий: https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- Смотрите также: [Атлас моделей машинного обучения](https://adminmrobo.github.io/machine_learning_model_atlas/) · [Атлас структур нейросетей](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (сравнение с обучением с подкреплением в 6-0)
- Первоисточник: Ahn Sangsun, «Применение моделирования на основе обучения с подкреплением для восполнения неполных команд», материалы доклада на Langcon 2026 (редакция от 2026-02-28)

Автор · Ан Сан Сун (www.ahnboat.xyz) · генеральный директор M-Robo

## Язык

Этот цикл доступен на корейском языке и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется переведённая версия. Если открыт адрес перевода, страница открывается как есть.
- Добавив к адресу `?lang=en`, можно сразу открыть нужный язык.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## Оглавление

| Глава | Файлы | подглава |
|---|---|---|
| Оглавление | `index.html` | Три строки · персонажи · общая картина · оглавление |
| 1 Почему скромный робот | `ch1_why.html` | Три риска · гибридная стратегия · структура Pi Car X · конвейер в три этапа |
| 2 Курс 01 Текстовый интеллект | `ch2_text.html` | Создание данных · семантическое расстояние и порог 0,40 · гибрид словарь + ИИ · иллюзия точности 99% (предательство) |
| 3 Курс 02 Визуальный интеллект | `ch3_image.html` | Буквы как картинки · набор шрифтов · отчёт модели классификации |
| 4 Курс 03 Интеллект камеры | `ch4_camera.html` | Слабое и сильное загрязнение · обучение на смеси и кривая падения · байесовская политика 90·70 |
| 5 Курс 04 Голосовой интеллект | `ch5_voice.html` | Волна и спектрограмма · наборы данных 1–3 · отчёт (48,0%) · слияние трёх чувств |
| 6 Учим скромности наградами | `ch6_rl.html` | Чем отличается обучение с подкреплением (сравнение с атласами машинного обучения и нейросетей) · основы обучения с подкреплением (бегущий робот) · две таблицы наград · турнир «Умнейший в мире» · 3D-карта порога · проверка «наоборот» |
| 7 От виртуального к реальному | `ch7_sim2real.html` | Четыре класса · симулятор PyGame · Sim-to-Real Pi Car X · поток данных |
| 8 Заключение · приложения | `ch8_appendix.html` | Применение и 8-недельная дорожная карта · четыре приложения с кодом · технологический стек и воспроизводимость |
| 9 Попробуйте сами · 3D-бегун-виртуал | `ch9_general.html` | Практическое руководство: что обучаем · подготовка · обучение · видео и панель · меняем награды (исходный код `code/ch9_humanoid/`, картинки и видео — ожидаемые экраны) |

## Папка

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **Примечание к code/** Ключ Google API, бывший в исходных ноутбуках, из очищенной версии удалён. Для запуска вставьте свой ключ в переменную окружения `GOOGLE_API_KEY`.

## Принцип обозначения чисел

Значения из таблиц и рисунков доклада отмечены как «значения из материалов доклада», а экспериментальные значения этой страницы — как «для пояснения». Различие между сводным графиком доклада (слайд 12, победитель RandomForest) и итоговой таблицей оценок (средняя награда, 1-е место Logistic 0,4) описано в 6-3.

Значения, взятые из журнала выполнения кода, помечены как «по коду» и «выполнение кода». График доклада (CNN) и загруженный код (MLP) — разные модели, поэтому в 4-2 они нарисованы отдельно. Границы классов симулятора (порог 0,40 · классы 85%/60%) и пример отрицательной формулировки — в 7-1 и 7-2.

## Авторское право

Авторские права на имена персонажей, их описания и изображения принадлежат Ан Сан Суну. Без разрешения их использовать нельзя.

---

<a id="vi"></a>

# Xin lỗi, tôi nghe chưa rõ... Học tăng cường và suy luận Bayes của robot vượt qua lệnh văn bản không hoàn chỉnh

> Phòng thí nghiệm robot khiêm tốn · Giải thích bài trình bày [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) (2026-02-28 phiên chiều 3, [Lịch trình](https://songys.github.io/2026Langcon/schedule.html))

Dự án làm cho robot nhận lệnh không hoàn chỉnh (lỗi chính tả · chữ mờ · lí nhí) không cố di chuyển miễn cưỡng mà hỏi lại khi độ tin cậy thấp, được trình bày qua 9 chương giải thích tương tác (36 mục) dành cho người không chuyên. Tiến sĩ · trợ lý Haru · nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt, cùng thực tập sinh Sia · Moa và các nhân vật X1~X3 chưa công bố.

- Trang: https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html
- Phân loại: danh mục www.ahnboat.xyz › **Articles & Presentations** › **Bài trình bày hội nghị** › AI·Robot
- Kho mã: https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- Xem thêm: [Sách tra mô hình học máy](https://adminmrobo.github.io/machine_learning_model_atlas/) · [Sách tra cấu trúc mạng nơ-ron](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (so sánh học tăng cường ở 6-0)
- Tài liệu gốc: Ahn Sangsun, 「Ứng dụng mô hình hóa học tăng cường để bổ sung lệnh không hoàn chỉnh」, tài liệu trình bày Langcon 2026 (bản 2026-02-28)

Biên soạn · Ahn Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo

## Ngôn ngữ

Chương trình này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là một ngôn ngữ được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## Mục lục

| Chương | Tệp | Mục nhỏ |
|---|---|---|
| Mục lục | `index.html` | Tóm tắt 3 dòng · Nhân vật · Bức tranh tổng thể · Mục lục |
| 1 Vì sao robot phải khiêm tốn | `ch1_why.html` | Ba rủi ro · Chiến lược lai · Cấu trúc Pi Car X · Pipeline 3 bước |
| 2 Khóa 01 Trí tuệ văn bản | `ch2_text.html` | Tạo dữ liệu · Khoảng cách ngữ nghĩa và ngưỡng 0.40 · Lai từ điển + AI · Ảo tưởng độ chính xác 99% (phản bội) |
| 3 Khóa 02 Trí tuệ hình ảnh | `ch3_image.html` | Biến chữ thành hình · Bộ dữ liệu font · Bảng điểm mô hình phân loại |
| 4 Khóa 03 Trí tuệ camera | `ch4_camera.html` | Nhiễm bẩn nhẹ·nặng · Học trộn và đường suy giảm · Chính sách Bayes 90·70 |
| 5 Khóa 04 Trí tuệ âm thanh | `ch5_voice.html` | Sóng âm và phổ · Bộ dữ liệu 1~3 · Bảng điểm (48.0%) · Gộp ba cảm biến |
| 6 Dạy sự khiêm tốn bằng phần thưởng | `ch6_rl.html` | Học tăng cường khác gì (so sánh với sách tra học máy·mạng nơ-ron) · Cơ bản học tăng cường (robot chạy) · Hai bảng phần thưởng · Đại hội trí tuệ thiên hạ đệ nhất · Bản đồ 3D ngưỡng · Kiểm chứng ngược |
| 7 Từ ảo đến thật | `ch7_sim2real.html` | Bốn hạng · Mô phỏng PyGame · Sim-to-Real Pi Car X · Luồng dữ liệu |
| 8 Kết · phụ lục | `ch8_appendix.html` | Ứng dụng và lộ trình 8 tuần · Bốn đoạn mã phụ lục · Ngăn xếp kỹ thuật và khả năng tái lập |
| 9 Tự thử · vận động viên ảo 3D | `ch9_general.html` | Hướng dẫn thực hành: học cái gì · chuẩn bị · huấn luyện · video và bảng điều khiển · thử đổi phần thưởng (mã nguồn `code/ch9_humanoid/`, hình·video là màn hình dự kiến) |

## Thư mục

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **Lưu ý code/** Khóa API Google có trong notebook gốc đã được xóa khỏi bản tổng hợp. Để chạy, hãy đặt khóa của bạn vào biến môi trường `GOOGLE_API_KEY`.

## Nguyên tắc hiển thị số

Giá trị lấy từ bảng và hình của bài trình bày được ghi là "giá trị bài trình bày", còn giá trị thí nghiệm do trang này tạo ra được ghi riêng là "minh họa". Sự khác nhau giữa biểu đồ tóm tắt slide 12 (đánh dấu RandomForest thắng) và bảng đánh giá cuối (phần thưởng trung bình cao nhất Logistic 0.4) được ghi ở 6-3.

Giá trị lấy từ nhật ký chạy mã được ghi là "theo mã thực tế" · "chạy mã". Biểu đồ bài trình bày (CNN) và mã đã tải lên (MLP) khác mô hình nên được vẽ riêng ở 4-2; ngưỡng hạng của mô phỏng (chạy 0.40 · hạng 85%/60%) và các ví dụ phủ định được nêu ở 7-1·7-2.

## Bản quyền

Tên nhân vật, thiết lập và hình vẽ thuộc bản quyền của Ahn Sangsun, không được sử dụng khi chưa có sự cho phép.

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 没听清楚……克服不完整文字指令的机器人的强化学习与贝叶斯推断

> 谦逊的机器人实验室 · [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) 发表解说 (2026-02-28 下午场次3，[发表日程](https://songys.github.io/2026Langcon/schedule.html))

本项目将接收到不完整指令（错字 · 模糊的文字 · 含糊的发音）的机器人，设计为不硬行动作，而在把握不足时主动追问，并以面向非专业读者的交互式解说分为9章（36个中章节）呈现。由博士 · 助手小哈 · 果蝇研究员 · 算盘宝主持，实习生西娅 · 茉雅以及未公开的伙伴X1~X3也会登场。

- 网站：https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html
- 分类：www.ahnboat.xyz 目录 › **Articles & Presentations** › **学术会议发表** › AI·机器人
- 仓库：https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- 延伸阅读：[机器学习模型图鉴](https://adminmrobo.github.io/machine_learning_model_atlas/) · [神经网络结构图鉴](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)（在6-0中与强化学习比较）
- 原始资料：安相善，「用于弥补不完整指令的强化学习建模应用方案」，Langcon 2026发表资料（2026-02-28版）

撰稿 · 安相善 (www.ahnboat.xyz) · M-Robo 公司CEO

## 语言

本系列提供韩语原版及6种外语版本。

- 选择方法：在页面最上方菜单的🌐语言选择框或右下角的🌐横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，会切换到对应语言版。若以翻译版地址进入则直接打开。
- 在网址末尾加上`?lang=en`等即可直接以该语言打开。
- 语言版文件名格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## 目录

| 章 | 文件 | 中章节 |
|---|---|---|
| 目录 | `index.html` | 3行摘要 · 登场人物 · 全景图 · 目录 |
| 1 为什么要谦逊的机器人 | `ch1_why.html` | 三种风险 · 混合策略 · Pi Car X结构 · 3步流水线 |
| 2 过程01 文字智能 | `ch2_text.html` | 数据制作 · 语义距离与阈值0.40 · 词典 + AI混合 · 准确率99%的幻象（背叛） |
| 3 过程02 图像智能 | `ch3_image.html` | 把文字变成图像 · 字体数据集 · 分类模型成绩单 |
| 4 过程03 相机智能 | `ch4_camera.html` | 轻度·重度污染 · 混合学习与下降曲线 · 贝叶斯90·70策略 |
| 5 过程04 语音智能 | `ch5_voice.html` | 波形与频谱图 · 数据集1~3号 · 成绩单（48.0%）· 三种感官融合 |
| 6 用奖励教会谦逊 | `ch6_rl.html` | 强化学习有何不同（与机器学习·神经网络图鉴比较）· 强化学习基础（奔跑的机器人）· 两套奖励表 · 天下第一智能大赛 · 阈值3D地图 · 反向验证 |
| 7 从虚拟到实体 | `ch7_sim2real.html` | 四个等级 · PyGame仿真器 · Pi Car X Sim-to-Real · 数据流 |
| 8 结语 · 附录 | `ch8_appendix.html` | 用途与8周路线图 · 附录代码四个 · 技术栈与可复现性 |
| 9 亲自动手 · 3D虚拟跑者 | `ch9_general.html` | 实践指南：学习什么 · 准备 · 学习 · 视频与仪表盘 · 改变奖励（源代码`code/ch9_humanoid/`，图像·视频为预期画面） |

## 文件夹

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **code/ 注意** 原始笔记本中的Google API密钥已全部从整理版中删除。运行时请以环境变量`GOOGLE_API_KEY`填入您自己的密钥。

## 数字标示原则

从发表表格·图中取得的数值标为"发表资料数值"，本页制作的实验数值标为"说明用"。发表第12页摘要图（标示RandomForest获胜）与最终评估表（平均奖励第1名Logistic 0.4）不一致之处已在6-3中说明。

从代码运行记录取得的数值标为"实际代码基准"·"代码运行"。发表图（CNN）与上传代码（MLP）模型不同，因此在4-2中另行绘制；仿真器的等级边界（运行0.40 · 等级85%/60%）与否定句运行案例见7-1·7-2。

## 版权

角色名称、设定与图像的版权归安相善所有，未经许可不得使用。

---

<a id="en"></a>

# I didn't quite catch that... Reinforcement learning and Bayesian inference for robots that overcome incomplete text commands

> Humble Robot Lab · commentary on [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) (2026-02-28 afternoon session 3, [schedule](https://songys.github.io/2026Langcon/schedule.html))

A project in which a robot that receives imperfect commands (typos, blurry characters, mumbling) asks a question when its confidence is low instead of forcing its way ahead, presented as an interactive commentary of 9 chapters (36 minor chapters) for non-specialist readers. The Doctor, assistant Haru, the Fruit Fly Researcher, and AbaBot guide the reader, with Intern Sia, Moa, and the unreleased X1–X3 also appearing.

- Site: https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html
- Category: www.ahnboat.xyz catalog › **Articles & Presentations** › **Conference presentations** › AI·Robotics
- Repository: https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- See also: [Machine learning model atlas](https://adminmrobo.github.io/machine_learning_model_atlas/) · [Neural network atlas](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (compared with reinforcement learning in 6-0)
- Original source: Ahn Sangsun, "Applying reinforcement-learning modeling to complement incomplete commands", Langcon 2026 presentation materials (2026-02-28 edition)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc.

## Language

This series is available in the original Korean and in six foreign-language editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: when you first visit the Korean page, if your browser language is supported, you're moved to that language edition. If you enter through a translated address, it opens as is.
- Append `?lang=en` (or similar) to the address to open it directly in that language.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Chapter | Files | Number |
|---|---|---|
| Contents | `index.html` | Three-line summary · cast · big picture · contents |
| 1 Why a humble robot? | `ch1_why.html` | Three risks · hybrid strategy · Pi Car X structure · 3-stage pipeline |
| 2 Course 01 Text intelligence | `ch2_text.html` | Building data · semantic distance and the 0.40 threshold · dictionary + AI hybrid · the illusion of 99% accuracy (betrayal) |
| 3 Course 02 Image intelligence | `ch3_image.html` | Turning text into images · font dataset · classification model scorecard |
| 4 Course 03 Camera intelligence | `ch4_camera.html` | Weak and heavy contamination · mixed training and the drop curve · Bayesian 90·70 policy |
| 5 Course 04 Voice intelligence | `ch5_voice.html` | Waveforms and spectrograms · datasets 1–3 · scorecard (48.0%) · three-sense fusion |
| 6 Teaching humility with rewards | `ch6_rl.html` | How reinforcement learning is different (compared with the machine-learning and neural-network atlases) · RL basics (the running robot) · two reward tables · the World's No. 1 Intelligence Contest · 3D map of thresholds · reverse-thinking verification |
| 7 From virtual to physical | `ch7_sim2real.html` | Four grades · PyGame simulator · Pi Car X Sim-to-Real · data flow |
| 8 Closing · appendix | `ch8_appendix.html` | Applications and 8-week roadmap · four appendix code files · technology stack and reproducibility |
| 9 Try it yourself · 3D virtual runner | `ch9_general.html` | Practice guide: what to train · preparation · training · videos and dashboard · changing rewards (source code `code/ch9_humanoid/`; images and videos are expected screens) |

## Folders

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **code/ notice** The Google API key that was in the original notebooks has been removed from the cleaned-up version. To run it, set your own key in the environment variable `GOOGLE_API_KEY`.

## Principles for numbers

Values taken from the presentation's tables and figures are labeled "presentation value", and experimental values this page produced are labeled "illustrative" separately. The differences between the presentation's summary graph on slide 12 (RandomForest marked as winner) and the final evaluation table (average reward top: Logistic 0.4) are noted in 6-3.

Values taken from code execution logs are labeled "actual code basis" and "code run". The presentation's graph (CNN) and the uploaded code (MLP) use different models, so they are drawn separately in 4-2; the simulator's grade boundaries (run 0.40 · grade 85%/60%) and examples of negative-sentence execution are in 7-1 and 7-2.

## Copyright

The copyright in the character names, settings, and drawings belongs to Ahn Sangsun and may not be used without permission.

---

<a id="zh"></a>

# 没听清楚……克服不完整文字指令的机器人的强化学习与贝叶斯推断

> 谦逊的机器人实验室 · [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) 发表解说 (2026-02-28 下午场次3，[发表日程](https://songys.github.io/2026Langcon/schedule.html))

本项目将接收到不完整指令（错字 · 模糊的文字 · 含糊的发音）的机器人，设计为不硬行动作，而在把握不足时主动追问，并以面向非专业读者的交互式解说分为9章（36个中章节）呈现。由博士 · 助手小哈 · 果蝇研究员 · 算盘宝主持，实习生西娅 · 茉雅以及未公开的伙伴X1~X3也会登场。

- 网站：https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html
- 分类：www.ahnboat.xyz 目录 › **Articles & Presentations** › **学术会议发表** › AI·机器人
- 仓库：https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- 延伸阅读：[机器学习模型图鉴](https://adminmrobo.github.io/machine_learning_model_atlas/) · [神经网络结构图鉴](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)（在6-0中与强化学习比较）
- 原始资料：安相善，「用于弥补不完整指令的强化学习建模应用方案」，Langcon 2026发表资料（2026-02-28版）

撰稿 · 安相善 (www.ahnboat.xyz) · M-Robo 公司CEO

## 语言

本系列提供韩语原版及6种外语版本。

- 选择方法：在页面最上方菜单的🌐语言选择框或右下角的🌐横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，会切换到对应语言版。若以翻译版地址进入则直接打开。
- 在网址末尾加上`?lang=en`等即可直接以该语言打开。
- 语言版文件名格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## 目录

| 章 | 文件 | 中章节 |
|---|---|---|
| 目录 | `index.html` | 3行摘要 · 登场人物 · 全景图 · 目录 |
| 1 为什么要谦逊的机器人 | `ch1_why.html` | 三种风险 · 混合策略 · Pi Car X结构 · 3步流水线 |
| 2 过程01 文字智能 | `ch2_text.html` | 数据制作 · 语义距离与阈值0.40 · 词典 + AI混合 · 准确率99%的幻象（背叛） |
| 3 过程02 图像智能 | `ch3_image.html` | 把文字变成图像 · 字体数据集 · 分类模型成绩单 |
| 4 过程03 相机智能 | `ch4_camera.html` | 轻度·重度污染 · 混合学习与下降曲线 · 贝叶斯90·70策略 |
| 5 过程04 语音智能 | `ch5_voice.html` | 波形与频谱图 · 数据集1~3号 · 成绩单（48.0%）· 三种感官融合 |
| 6 用奖励教会谦逊 | `ch6_rl.html` | 强化学习有何不同（与机器学习·神经网络图鉴比较）· 强化学习基础（奔跑的机器人）· 两套奖励表 · 天下第一智能大赛 · 阈值3D地图 · 反向验证 |
| 7 从虚拟到实体 | `ch7_sim2real.html` | 四个等级 · PyGame仿真器 · Pi Car X Sim-to-Real · 数据流 |
| 8 结语 · 附录 | `ch8_appendix.html` | 用途与8周路线图 · 附录代码四个 · 技术栈与可复现性 |
| 9 亲自动手 · 3D虚拟跑者 | `ch9_general.html` | 实践指南：学习什么 · 准备 · 学习 · 视频与仪表盘 · 改变奖励（源代码`code/ch9_humanoid/`，图像·视频为预期画面） |

## 文件夹

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **code/ 注意** 原始笔记本中的Google API密钥已全部从整理版中删除。运行时请以环境变量`GOOGLE_API_KEY`填入您自己的密钥。

## 数字标示原则

从发表表格·图中取得的数值标为"发表资料数值"，本页制作的实验数值标为"说明用"。发表第12页摘要图（标示RandomForest获胜）与最终评估表（平均奖励第1名Logistic 0.4）不一致之处已在6-3中说明。

从代码运行记录取得的数值标为"实际代码基准"·"代码运行"。发表图（CNN）与上传代码（MLP）模型不同，因此在4-2中另行绘制；仿真器的等级边界（运行0.40 · 等级85%/60%）与否定句运行案例见7-1·7-2。

## 版权

角色名称、设定与图像的版权归安相善所有，未经许可不得使用。

---

<a id="ja"></a>

# Sorry, I didn't catch that... Reinforcement learning and Bayesian inference for a robot that overcomes incomplete text commands

> 謙虚なロボット研究室 · [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) 発表解説（2026-02-28 午後セッション3、[発表日程](https://songys.github.io/2026Langcon/schedule.html)）

不完全な命令（誤字・かすれた文字・つぶやき）を受けたロボットが、無理に動かず、確信が低ければ聞き返すよう作られたプロジェクトを、非専門の読者向けのインタラクティブ解説9章（中章36項目）で解きほぐしました。博士・助手のハル・ショウジョウバエ研究員・アバボットが進行し、インターンのシア・モアと未公開の仲間X1〜X3も登場します。

- サイト: https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html
- 分類: www.ahnboat.xyz カタログ › **Articles & Presentations** › **学術大会発表** › AI・ロボット
- リポジトリ: https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- あわせて見る: [機械学習モデル図鑑](https://adminmrobo.github.io/machine_learning_model_atlas/) · [ニューラルネットワーク構造図鑑](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)（6-0で強化学習と比較）
- 原資料: アン・サンソン、「不完全な命令を補うための強化学習モデリング適用案」、Langcon 2026 発表資料（2026-02-28版）

執筆 · アン・サンソン（www.ahnboat.xyz）· (株)M-Robo 代表

## 言語

このシリーズは韓国語の原本と外国語版6言語で見ることができます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ったとき、ブラウザの言語が対応言語であればその言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語でそのまま開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## 目次

| 章 | ファイル | 中チャプター |
|---|---|---|
| 目次 | `index.html` | 3行要約 · 登場人物 · 全体像 · 目次 |
| 1 なぜ謙虚なロボットか | `ch1_why.html` | 三つの危険 · ハイブリッド戦略 · Pi Car Xの構造 · 3段階パイプライン |
| 2 過程01 テキスト知能 | `ch2_text.html` | データ作り · 意味距離としきい値0.40 · 辞書 + AIのハイブリッド · 正解率99%の幻（裏切り） |
| 3 過程02 画像知能 | `ch3_image.html` | 文字を絵に · フォントのデータセット · 分類モデルの成績表 |
| 4 過程03 カメラ知能 | `ch4_camera.html` | 弱い・強い汚れ · 混合学習と低下曲線 · ベイズ90・70ポリシー |
| 5 過程04 音声知能 | `ch5_voice.html` | 波形とスペクトログラム · データセット1〜3番 · 成績表（48.0%） · 三感覚の融合 |
| 6 報酬で謙虚さを教える | `ch6_rl.html` | 強化学習は何が違うのか（機械学習・ニューラルネットワーク図鑑と比較） · 強化学習の基本（走るロボット） · 報酬表2種類 · 天下一知能大会 · しきい値の3D地図 · 逆発想の検証 |
| 7 仮想から実機へ | `ch7_sim2real.html` | 4つの等級 · PyGameシミュレーター · Pi Car X Sim-to-Real · データの流れ |
| 8 締めくくり · 付録 | `ch8_appendix.html` | 使い道と8週間のロードマップ · 付録のコード4つ · 技術スタックと再現性 |
| 9 自分で試す · 3D仮想走者 | `ch9_general.html` | 実習ガイド: 何を学習させるか · 準備 · 学習 · 映像とダッシュボード · 報酬を変えてみる（ソースコード `code/ch9_humanoid/`、図・映像は予想画面） |

## フォルダ

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **code/ のお知らせ** 元のノートブックにあったGoogle APIキーは、整理版からすべて削除しました。実行するには自分のキーを環境変数 `GOOGLE_API_KEY` に入れてください。

## 数字表示の原則

発表の表・図から写した値は「発表資料の値」、このページが作った実験の値は「説明用」として別に表示しました。発表12ページの要約グラフ（RandomForestが優勝表示）と最終評価の表（平均報酬1位のLogistic 0.4）が違う点は6-3に書いています。

コード実行の記録から写した値は「実際のコード基準」「コード実行」として表示しました。発表のグラフ（CNN）とアップロードされたコード（MLP）はモデルが違うため4-2に別に描き、シミュレーターの等級の境界（実行0.40・等級85%/60%）と否定文の実行例は7-1・7-2にあります。

## 著作権

キャラクター名・設定・絵の著作権はアン・サンソンにあり、許可なく使用することはできません。

---

<a id="uz"></a>

# Eshitmadim... Toʻliq boʻlmagan matn buyrugʻini yengadigan robotning mustahkamlovchi oʻrganishi va Bayes xulosasi

> Kamtarin robot laboratoriyasi · [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) taqdimot sharhi (2026-02-28 tushdan keyingi 3-sessiya, [taqdimot jadvali](https://songys.github.io/2026Langcon/schedule.html))

To'liq bo'lmagan buyruq (imloviy xato · xira belgi · pichirlash) olgan robot zoʻrlab harakat qilmasligini, ishonchi past boʻlsa soʻrashini koʻrsatuvchi loyiha noutexnik oʻquvchi uchun interaktiv sharhda 9 bob (36 ta kichik bob)da tushuntirilgan. Doktor · yordamchi Haru · Meva pashshasi tadqiqotchisi · AbaBot yetakchilik qiladi; yordamchi Sia · Moa va nashr etilmagan oila a'zolari X1~X3 ham ishtirok etadi.

- Sayt: https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html
- Toifa: www.ahnboat.xyz katalogi › **Articles & Presentations** › **Ilmiy konferensiya taqdimotlari** › AI·robot
- Ombor: https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- Shuningdek koʻring: [Mashinaviy oʻqitish modellari katalogi](https://adminmrobo.github.io/machine_learning_model_atlas/) · [Neyron tarmoq tuzilmalari katalogi](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (6-0 da mustahkamlovchi oʻrganish bilan solishtirilgan)
- Asl maʼlumot: Ahn Sangsun, «Toʻliq boʻlmagan buyruqni toʻldirish uchun mustahkamlovchi oʻrganish modelini qoʻllash», Langcon 2026 taqdimot materiali (2026-02-28 nashri)

Muallif · Ahn Sangsun (www.ahnboat.xyz) · (M-Robo kompaniyasi) rahbari

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet tilidagi variantda koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovchi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda, brauzer tili qoʻllanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda toʻgʻridan ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija

| bob | Fayllar | o‘rta bob |
|---|---|---|
| Mundarija | `index.html` | 3 qatorli xulosa · qahramonlar · katta manzara · mundarija |
| 1 Nega kamtarin robot kerak | `ch1_why.html` | Uch xavf · gibrid strategiya · Pi Car X tuzilmasi · 3 bosqichli quvur |
| 2 Bosqich 01 Matn intellekti | `ch2_text.html` | Maʼlumot yaratish · maʼno masofasi va 0.40 chegarasi · lugʻat + AI gibridi · 99% aniqlikning xayoli (xiyonat) |
| 3 Bosqich 02 Tasvir intellekti | `ch3_image.html` | Harfni rasmga aylantirish · shrift maʼlumotlar toʻplami · tasniflash modeli natijalari |
| 4 Bosqich 03 Kamera intellekti | `ch4_camera.html` | Kuchsiz va kuchli ifloslanish · aralash oʻrganish va pasayish egri chizigʻi · Bayes 90·70 siyosati |
| 5 Bosqich 04 Ovoz intellekti | `ch5_voice.html` | Toʻlqin va spektrogramma · maʼlumot toʻplami 1~3 · natija (48.0%) · uch sezgi birlashmasi |
| 6 Kamtarlikni mukofot bilan oʻrgatish | `ch6_rl.html` | Mustahkamlovchi oʻrganish nimasi bilan farq qiladi (mashinaviy oʻqitish va neyron tarmoq katalogi bilan solishtirish) · asoslari (yuguruvchi robot) · ikki mukofot jadvali · Hammadan aqlli tanlov · chegara 3D xaritasi · teskari tekshiruv |
| 7 Virtualdan realga | `ch7_sim2real.html` | Toʻrt daraja · PyGame simulyatori · Pi Car X Sim-to-Real · maʼlumot oqimi |
| 8 Xulosa · ilova | `ch8_appendix.html` | Qoʻllanish va 8 haftalik yoʻl xaritasi · toʻrtta ilova kodi · texnologik stek va takrorlanuvchanlik |
| 9 Oʻzingiz sinab koʻring · 3D virtual yuguruvchi | `ch9_general.html` | Amaliy qoʻllanma: nimani oʻqitamiz · tayyorgarlik · oʻqitish · video va panel · mukofotni oʻzgartirish (manba kod `code/ch9_humanoid/`, rasm va videolar kutilayotgan ekran) |

## Papka

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **code/ eslatmasi** Asl daftarda boʻlgan Google API kaliti toza nusxadan olib tashlangan. Ishga tushirish uchun oʻz kalitingizni `GOOGLE_API_KEY` muhit oʻzgaruvchisiga qoʻying.

## Raqamlarni belgilash tamoyili

Taqdimot jadvallari va rasmlaridan olingan qiymatlar "taqdimot materialidagi qiymat", bu sahifa tajribalari "tushuntirish uchun" deb alohida belgilangan. Taqdimot 12-sahifasidagi xulosa grafigi (RandomForest gʻolib belgisi) va yakuniy baholash jadvali (oʻrtacha mukofot boʻyicha 1-oʻrin Logistic 0.4) bir-biridan farq qilishi 6-3 da yozilgan.

Kod ishga tushirish yozuvlaridan olingan qiymatlar "haqiqiy kod asosida" va "kod ijrosi" deb belgilangan. Taqdimot grafigi (CNN) va yuklangan kod (MLP) modeli boshqa boʻlgani uchun 4-2 da alohida chizilgan; simulyatorning daraja chegaralari (ijro 0.40 · daraja 85%/60%) va inkor gapli ijro misollari 7-1·7-2 da.

## Mualliflik huquqi

Qahramonlar nomi, sozlamalari va rasmlarining mualliflik huquqi Ahn Sangsunga tegishli va ruxsatsiz ishlatilishi mumkin emas.

---

<a id="ru"></a>

# Не расслышал... Обучение с подкреплением и байесовский вывод для робота, который справляется с неполными текстовыми командами

> Лаборатория скромного робота · Разбор доклада на [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) (2026-02-28, дневная сессия 3, [расписание докладов](https://songys.github.io/2026Langcon/schedule.html))

Цикл из 9 глав (36 подразделов) с интерактивными объяснениями для неспециалистов о роботе, которого неполные команды (опечатки, размытые буквы, невнятная речь) не заставляют действовать наугад, а при низкой уверенности побуждают переспрашивать. Ведут Доктор, ассистент Хару, Исследователь-дрозофила и АбаБот, а также выступают стажёрки Сия и Моа и секретные члены команды X1–X3.

- Сайт: https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html
- Раздел: каталог www.ahnboat.xyz › **Articles & Presentations** › **Доклады на конференциях** › ИИ и роботы
- Репозиторий: https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- Смотрите также: [Атлас моделей машинного обучения](https://adminmrobo.github.io/machine_learning_model_atlas/) · [Атлас структур нейросетей](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (сравнение с обучением с подкреплением в 6-0)
- Первоисточник: Ahn Sangsun, «Применение моделирования на основе обучения с подкреплением для восполнения неполных команд», материалы доклада на Langcon 2026 (редакция от 2026-02-28)

Автор · Ан Сан Сун (www.ahnboat.xyz) · генеральный директор M-Robo

## Язык

Этот цикл доступен на корейском языке и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется переведённая версия. Если открыт адрес перевода, страница открывается как есть.
- Добавив к адресу `?lang=en`, можно сразу открыть нужный язык.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## Оглавление

| Глава | Файлы | подглава |
|---|---|---|
| Оглавление | `index.html` | Три строки · персонажи · общая картина · оглавление |
| 1 Почему скромный робот | `ch1_why.html` | Три риска · гибридная стратегия · структура Pi Car X · конвейер в три этапа |
| 2 Курс 01 Текстовый интеллект | `ch2_text.html` | Создание данных · семантическое расстояние и порог 0,40 · гибрид словарь + ИИ · иллюзия точности 99% (предательство) |
| 3 Курс 02 Визуальный интеллект | `ch3_image.html` | Буквы как картинки · набор шрифтов · отчёт модели классификации |
| 4 Курс 03 Интеллект камеры | `ch4_camera.html` | Слабое и сильное загрязнение · обучение на смеси и кривая падения · байесовская политика 90·70 |
| 5 Курс 04 Голосовой интеллект | `ch5_voice.html` | Волна и спектрограмма · наборы данных 1–3 · отчёт (48,0%) · слияние трёх чувств |
| 6 Учим скромности наградами | `ch6_rl.html` | Чем отличается обучение с подкреплением (сравнение с атласами машинного обучения и нейросетей) · основы обучения с подкреплением (бегущий робот) · две таблицы наград · турнир «Умнейший в мире» · 3D-карта порога · проверка «наоборот» |
| 7 От виртуального к реальному | `ch7_sim2real.html` | Четыре класса · симулятор PyGame · Sim-to-Real Pi Car X · поток данных |
| 8 Заключение · приложения | `ch8_appendix.html` | Применение и 8-недельная дорожная карта · четыре приложения с кодом · технологический стек и воспроизводимость |
| 9 Попробуйте сами · 3D-бегун-виртуал | `ch9_general.html` | Практическое руководство: что обучаем · подготовка · обучение · видео и панель · меняем награды (исходный код `code/ch9_humanoid/`, картинки и видео — ожидаемые экраны) |

## Папка

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **Примечание к code/** Ключ Google API, бывший в исходных ноутбуках, из очищенной версии удалён. Для запуска вставьте свой ключ в переменную окружения `GOOGLE_API_KEY`.

## Принцип обозначения чисел

Значения из таблиц и рисунков доклада отмечены как «значения из материалов доклада», а экспериментальные значения этой страницы — как «для пояснения». Различие между сводным графиком доклада (слайд 12, победитель RandomForest) и итоговой таблицей оценок (средняя награда, 1-е место Logistic 0,4) описано в 6-3.

Значения, взятые из журнала выполнения кода, помечены как «по коду» и «выполнение кода». График доклада (CNN) и загруженный код (MLP) — разные модели, поэтому в 4-2 они нарисованы отдельно. Границы классов симулятора (порог 0,40 · классы 85%/60%) и пример отрицательной формулировки — в 7-1 и 7-2.

## Авторское право

Авторские права на имена персонажей, их описания и изображения принадлежат Ан Сан Суну. Без разрешения их использовать нельзя.

---

<a id="vi"></a>

# Xin lỗi, tôi nghe chưa rõ... Học tăng cường và suy luận Bayes của robot vượt qua lệnh văn bản không hoàn chỉnh

> Phòng thí nghiệm robot khiêm tốn · Giải thích bài trình bày [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) (2026-02-28 phiên chiều 3, [Lịch trình](https://songys.github.io/2026Langcon/schedule.html))

Dự án làm cho robot nhận lệnh không hoàn chỉnh (lỗi chính tả · chữ mờ · lí nhí) không cố di chuyển miễn cưỡng mà hỏi lại khi độ tin cậy thấp, được trình bày qua 9 chương giải thích tương tác (36 mục) dành cho người không chuyên. Tiến sĩ · trợ lý Haru · nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt, cùng thực tập sinh Sia · Moa và các nhân vật X1~X3 chưa công bố.

- Trang: https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html
- Phân loại: danh mục www.ahnboat.xyz › **Articles & Presentations** › **Bài trình bày hội nghị** › AI·Robot
- Kho mã: https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- Xem thêm: [Sách tra mô hình học máy](https://adminmrobo.github.io/machine_learning_model_atlas/) · [Sách tra cấu trúc mạng nơ-ron](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (so sánh học tăng cường ở 6-0)
- Tài liệu gốc: Ahn Sangsun, 「Ứng dụng mô hình hóa học tăng cường để bổ sung lệnh không hoàn chỉnh」, tài liệu trình bày Langcon 2026 (bản 2026-02-28)

Biên soạn · Ahn Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo

## Ngôn ngữ

Chương trình này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là một ngôn ngữ được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## Mục lục

| Chương | Tệp | Mục nhỏ |
|---|---|---|
| Mục lục | `index.html` | Tóm tắt 3 dòng · Nhân vật · Bức tranh tổng thể · Mục lục |
| 1 Vì sao robot phải khiêm tốn | `ch1_why.html` | Ba rủi ro · Chiến lược lai · Cấu trúc Pi Car X · Pipeline 3 bước |
| 2 Khóa 01 Trí tuệ văn bản | `ch2_text.html` | Tạo dữ liệu · Khoảng cách ngữ nghĩa và ngưỡng 0.40 · Lai từ điển + AI · Ảo tưởng độ chính xác 99% (phản bội) |
| 3 Khóa 02 Trí tuệ hình ảnh | `ch3_image.html` | Biến chữ thành hình · Bộ dữ liệu font · Bảng điểm mô hình phân loại |
| 4 Khóa 03 Trí tuệ camera | `ch4_camera.html` | Nhiễm bẩn nhẹ·nặng · Học trộn và đường suy giảm · Chính sách Bayes 90·70 |
| 5 Khóa 04 Trí tuệ âm thanh | `ch5_voice.html` | Sóng âm và phổ · Bộ dữ liệu 1~3 · Bảng điểm (48.0%) · Gộp ba cảm biến |
| 6 Dạy sự khiêm tốn bằng phần thưởng | `ch6_rl.html` | Học tăng cường khác gì (so sánh với sách tra học máy·mạng nơ-ron) · Cơ bản học tăng cường (robot chạy) · Hai bảng phần thưởng · Đại hội trí tuệ thiên hạ đệ nhất · Bản đồ 3D ngưỡng · Kiểm chứng ngược |
| 7 Từ ảo đến thật | `ch7_sim2real.html` | Bốn hạng · Mô phỏng PyGame · Sim-to-Real Pi Car X · Luồng dữ liệu |
| 8 Kết · phụ lục | `ch8_appendix.html` | Ứng dụng và lộ trình 8 tuần · Bốn đoạn mã phụ lục · Ngăn xếp kỹ thuật và khả năng tái lập |
| 9 Tự thử · vận động viên ảo 3D | `ch9_general.html` | Hướng dẫn thực hành: học cái gì · chuẩn bị · huấn luyện · video và bảng điều khiển · thử đổi phần thưởng (mã nguồn `code/ch9_humanoid/`, hình·video là màn hình dự kiến) |

## Thư mục

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **Lưu ý code/** Khóa API Google có trong notebook gốc đã được xóa khỏi bản tổng hợp. Để chạy, hãy đặt khóa của bạn vào biến môi trường `GOOGLE_API_KEY`.

## Nguyên tắc hiển thị số

Giá trị lấy từ bảng và hình của bài trình bày được ghi là "giá trị bài trình bày", còn giá trị thí nghiệm do trang này tạo ra được ghi riêng là "minh họa". Sự khác nhau giữa biểu đồ tóm tắt slide 12 (đánh dấu RandomForest thắng) và bảng đánh giá cuối (phần thưởng trung bình cao nhất Logistic 0.4) được ghi ở 6-3.

Giá trị lấy từ nhật ký chạy mã được ghi là "theo mã thực tế" · "chạy mã". Biểu đồ bài trình bày (CNN) và mã đã tải lên (MLP) khác mô hình nên được vẽ riêng ở 4-2; ngưỡng hạng của mô phỏng (chạy 0.40 · hạng 85%/60%) và các ví dụ phủ định được nêu ở 7-1·7-2.

## Bản quyền

Tên nhân vật, thiết lập và hình vẽ thuộc bản quyền của Ahn Sangsun, không được sử dụng khi chưa có sự cho phép.

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Sorry, I didn't catch that... Reinforcement learning and Bayesian inference for a robot that overcomes incomplete text commands

> 謙虚なロボット研究室 · [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) 発表解説（2026-02-28 午後セッション3、[発表日程](https://songys.github.io/2026Langcon/schedule.html)）

不完全な命令（誤字・かすれた文字・つぶやき）を受けたロボットが、無理に動かず、確信が低ければ聞き返すよう作られたプロジェクトを、非専門の読者向けのインタラクティブ解説9章（中章36項目）で解きほぐしました。博士・助手のハル・ショウジョウバエ研究員・アバボットが進行し、インターンのシア・モアと未公開の仲間X1〜X3も登場します。

- サイト: https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html
- 分類: www.ahnboat.xyz カタログ › **Articles & Presentations** › **学術大会発表** › AI・ロボット
- リポジトリ: https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- あわせて見る: [機械学習モデル図鑑](https://adminmrobo.github.io/machine_learning_model_atlas/) · [ニューラルネットワーク構造図鑑](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)（6-0で強化学習と比較）
- 原資料: アン・サンソン、「不完全な命令を補うための強化学習モデリング適用案」、Langcon 2026 発表資料（2026-02-28版）

執筆 · アン・サンソン（www.ahnboat.xyz）· (株)M-Robo 代表

## 言語

このシリーズは韓国語の原本と外国語版6言語で見ることができます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ったとき、ブラウザの言語が対応言語であればその言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語でそのまま開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## 目次

| 章 | ファイル | 中チャプター |
|---|---|---|
| 目次 | `index.html` | 3行要約 · 登場人物 · 全体像 · 目次 |
| 1 なぜ謙虚なロボットか | `ch1_why.html` | 三つの危険 · ハイブリッド戦略 · Pi Car Xの構造 · 3段階パイプライン |
| 2 過程01 テキスト知能 | `ch2_text.html` | データ作り · 意味距離としきい値0.40 · 辞書 + AIのハイブリッド · 正解率99%の幻（裏切り） |
| 3 過程02 画像知能 | `ch3_image.html` | 文字を絵に · フォントのデータセット · 分類モデルの成績表 |
| 4 過程03 カメラ知能 | `ch4_camera.html` | 弱い・強い汚れ · 混合学習と低下曲線 · ベイズ90・70ポリシー |
| 5 過程04 音声知能 | `ch5_voice.html` | 波形とスペクトログラム · データセット1〜3番 · 成績表（48.0%） · 三感覚の融合 |
| 6 報酬で謙虚さを教える | `ch6_rl.html` | 強化学習は何が違うのか（機械学習・ニューラルネットワーク図鑑と比較） · 強化学習の基本（走るロボット） · 報酬表2種類 · 天下一知能大会 · しきい値の3D地図 · 逆発想の検証 |
| 7 仮想から実機へ | `ch7_sim2real.html` | 4つの等級 · PyGameシミュレーター · Pi Car X Sim-to-Real · データの流れ |
| 8 締めくくり · 付録 | `ch8_appendix.html` | 使い道と8週間のロードマップ · 付録のコード4つ · 技術スタックと再現性 |
| 9 自分で試す · 3D仮想走者 | `ch9_general.html` | 実習ガイド: 何を学習させるか · 準備 · 学習 · 映像とダッシュボード · 報酬を変えてみる（ソースコード `code/ch9_humanoid/`、図・映像は予想画面） |

## フォルダ

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **code/ のお知らせ** 元のノートブックにあったGoogle APIキーは、整理版からすべて削除しました。実行するには自分のキーを環境変数 `GOOGLE_API_KEY` に入れてください。

## 数字表示の原則

発表の表・図から写した値は「発表資料の値」、このページが作った実験の値は「説明用」として別に表示しました。発表12ページの要約グラフ（RandomForestが優勝表示）と最終評価の表（平均報酬1位のLogistic 0.4）が違う点は6-3に書いています。

コード実行の記録から写した値は「実際のコード基準」「コード実行」として表示しました。発表のグラフ（CNN）とアップロードされたコード（MLP）はモデルが違うため4-2に別に描き、シミュレーターの等級の境界（実行0.40・等級85%/60%）と否定文の実行例は7-1・7-2にあります。

## 著作権

キャラクター名・設定・絵の著作権はアン・サンソンにあり、許可なく使用することはできません。

---

<a id="en"></a>

# I didn't quite catch that... Reinforcement learning and Bayesian inference for robots that overcome incomplete text commands

> Humble Robot Lab · commentary on [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) (2026-02-28 afternoon session 3, [schedule](https://songys.github.io/2026Langcon/schedule.html))

A project in which a robot that receives imperfect commands (typos, blurry characters, mumbling) asks a question when its confidence is low instead of forcing its way ahead, presented as an interactive commentary of 9 chapters (36 minor chapters) for non-specialist readers. The Doctor, assistant Haru, the Fruit Fly Researcher, and AbaBot guide the reader, with Intern Sia, Moa, and the unreleased X1–X3 also appearing.

- Site: https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html
- Category: www.ahnboat.xyz catalog › **Articles & Presentations** › **Conference presentations** › AI·Robotics
- Repository: https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- See also: [Machine learning model atlas](https://adminmrobo.github.io/machine_learning_model_atlas/) · [Neural network atlas](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (compared with reinforcement learning in 6-0)
- Original source: Ahn Sangsun, "Applying reinforcement-learning modeling to complement incomplete commands", Langcon 2026 presentation materials (2026-02-28 edition)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc.

## Language

This series is available in the original Korean and in six foreign-language editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: when you first visit the Korean page, if your browser language is supported, you're moved to that language edition. If you enter through a translated address, it opens as is.
- Append `?lang=en` (or similar) to the address to open it directly in that language.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Chapter | Files | Number |
|---|---|---|
| Contents | `index.html` | Three-line summary · cast · big picture · contents |
| 1 Why a humble robot? | `ch1_why.html` | Three risks · hybrid strategy · Pi Car X structure · 3-stage pipeline |
| 2 Course 01 Text intelligence | `ch2_text.html` | Building data · semantic distance and the 0.40 threshold · dictionary + AI hybrid · the illusion of 99% accuracy (betrayal) |
| 3 Course 02 Image intelligence | `ch3_image.html` | Turning text into images · font dataset · classification model scorecard |
| 4 Course 03 Camera intelligence | `ch4_camera.html` | Weak and heavy contamination · mixed training and the drop curve · Bayesian 90·70 policy |
| 5 Course 04 Voice intelligence | `ch5_voice.html` | Waveforms and spectrograms · datasets 1–3 · scorecard (48.0%) · three-sense fusion |
| 6 Teaching humility with rewards | `ch6_rl.html` | How reinforcement learning is different (compared with the machine-learning and neural-network atlases) · RL basics (the running robot) · two reward tables · the World's No. 1 Intelligence Contest · 3D map of thresholds · reverse-thinking verification |
| 7 From virtual to physical | `ch7_sim2real.html` | Four grades · PyGame simulator · Pi Car X Sim-to-Real · data flow |
| 8 Closing · appendix | `ch8_appendix.html` | Applications and 8-week roadmap · four appendix code files · technology stack and reproducibility |
| 9 Try it yourself · 3D virtual runner | `ch9_general.html` | Practice guide: what to train · preparation · training · videos and dashboard · changing rewards (source code `code/ch9_humanoid/`; images and videos are expected screens) |

## Folders

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **code/ notice** The Google API key that was in the original notebooks has been removed from the cleaned-up version. To run it, set your own key in the environment variable `GOOGLE_API_KEY`.

## Principles for numbers

Values taken from the presentation's tables and figures are labeled "presentation value", and experimental values this page produced are labeled "illustrative" separately. The differences between the presentation's summary graph on slide 12 (RandomForest marked as winner) and the final evaluation table (average reward top: Logistic 0.4) are noted in 6-3.

Values taken from code execution logs are labeled "actual code basis" and "code run". The presentation's graph (CNN) and the uploaded code (MLP) use different models, so they are drawn separately in 4-2; the simulator's grade boundaries (run 0.40 · grade 85%/60%) and examples of negative-sentence execution are in 7-1 and 7-2.

## Copyright

The copyright in the character names, settings, and drawings belongs to Ahn Sangsun and may not be used without permission.

---

<a id="zh"></a>

# 没听清楚……克服不完整文字指令的机器人的强化学习与贝叶斯推断

> 谦逊的机器人实验室 · [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) 发表解说 (2026-02-28 下午场次3，[发表日程](https://songys.github.io/2026Langcon/schedule.html))

本项目将接收到不完整指令（错字 · 模糊的文字 · 含糊的发音）的机器人，设计为不硬行动作，而在把握不足时主动追问，并以面向非专业读者的交互式解说分为9章（36个中章节）呈现。由博士 · 助手小哈 · 果蝇研究员 · 算盘宝主持，实习生西娅 · 茉雅以及未公开的伙伴X1~X3也会登场。

- 网站：https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html
- 分类：www.ahnboat.xyz 目录 › **Articles & Presentations** › **学术会议发表** › AI·机器人
- 仓库：https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- 延伸阅读：[机器学习模型图鉴](https://adminmrobo.github.io/machine_learning_model_atlas/) · [神经网络结构图鉴](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)（在6-0中与强化学习比较）
- 原始资料：安相善，「用于弥补不完整指令的强化学习建模应用方案」，Langcon 2026发表资料（2026-02-28版）

撰稿 · 安相善 (www.ahnboat.xyz) · M-Robo 公司CEO

## 语言

本系列提供韩语原版及6种外语版本。

- 选择方法：在页面最上方菜单的🌐语言选择框或右下角的🌐横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，会切换到对应语言版。若以翻译版地址进入则直接打开。
- 在网址末尾加上`?lang=en`等即可直接以该语言打开。
- 语言版文件名格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## 目录

| 章 | 文件 | 中章节 |
|---|---|---|
| 目录 | `index.html` | 3行摘要 · 登场人物 · 全景图 · 目录 |
| 1 为什么要谦逊的机器人 | `ch1_why.html` | 三种风险 · 混合策略 · Pi Car X结构 · 3步流水线 |
| 2 过程01 文字智能 | `ch2_text.html` | 数据制作 · 语义距离与阈值0.40 · 词典 + AI混合 · 准确率99%的幻象（背叛） |
| 3 过程02 图像智能 | `ch3_image.html` | 把文字变成图像 · 字体数据集 · 分类模型成绩单 |
| 4 过程03 相机智能 | `ch4_camera.html` | 轻度·重度污染 · 混合学习与下降曲线 · 贝叶斯90·70策略 |
| 5 过程04 语音智能 | `ch5_voice.html` | 波形与频谱图 · 数据集1~3号 · 成绩单（48.0%）· 三种感官融合 |
| 6 用奖励教会谦逊 | `ch6_rl.html` | 强化学习有何不同（与机器学习·神经网络图鉴比较）· 强化学习基础（奔跑的机器人）· 两套奖励表 · 天下第一智能大赛 · 阈值3D地图 · 反向验证 |
| 7 从虚拟到实体 | `ch7_sim2real.html` | 四个等级 · PyGame仿真器 · Pi Car X Sim-to-Real · 数据流 |
| 8 结语 · 附录 | `ch8_appendix.html` | 用途与8周路线图 · 附录代码四个 · 技术栈与可复现性 |
| 9 亲自动手 · 3D虚拟跑者 | `ch9_general.html` | 实践指南：学习什么 · 准备 · 学习 · 视频与仪表盘 · 改变奖励（源代码`code/ch9_humanoid/`，图像·视频为预期画面） |

## 文件夹

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **code/ 注意** 原始笔记本中的Google API密钥已全部从整理版中删除。运行时请以环境变量`GOOGLE_API_KEY`填入您自己的密钥。

## 数字标示原则

从发表表格·图中取得的数值标为"发表资料数值"，本页制作的实验数值标为"说明用"。发表第12页摘要图（标示RandomForest获胜）与最终评估表（平均奖励第1名Logistic 0.4）不一致之处已在6-3中说明。

从代码运行记录取得的数值标为"实际代码基准"·"代码运行"。发表图（CNN）与上传代码（MLP）模型不同，因此在4-2中另行绘制；仿真器的等级边界（运行0.40 · 等级85%/60%）与否定句运行案例见7-1·7-2。

## 版权

角色名称、设定与图像的版权归安相善所有，未经许可不得使用。

---

<a id="ja"></a>

# Sorry, I didn't catch that... Reinforcement learning and Bayesian inference for a robot that overcomes incomplete text commands

> 謙虚なロボット研究室 · [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) 発表解説（2026-02-28 午後セッション3、[発表日程](https://songys.github.io/2026Langcon/schedule.html)）

不完全な命令（誤字・かすれた文字・つぶやき）を受けたロボットが、無理に動かず、確信が低ければ聞き返すよう作られたプロジェクトを、非専門の読者向けのインタラクティブ解説9章（中章36項目）で解きほぐしました。博士・助手のハル・ショウジョウバエ研究員・アバボットが進行し、インターンのシア・モアと未公開の仲間X1〜X3も登場します。

- サイト: https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html
- 分類: www.ahnboat.xyz カタログ › **Articles & Presentations** › **学術大会発表** › AI・ロボット
- リポジトリ: https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- あわせて見る: [機械学習モデル図鑑](https://adminmrobo.github.io/machine_learning_model_atlas/) · [ニューラルネットワーク構造図鑑](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)（6-0で強化学習と比較）
- 原資料: アン・サンソン、「不完全な命令を補うための強化学習モデリング適用案」、Langcon 2026 発表資料（2026-02-28版）

執筆 · アン・サンソン（www.ahnboat.xyz）· (株)M-Robo 代表

## 言語

このシリーズは韓国語の原本と外国語版6言語で見ることができます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ったとき、ブラウザの言語が対応言語であればその言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語でそのまま開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## 目次

| 章 | ファイル | 中チャプター |
|---|---|---|
| 目次 | `index.html` | 3行要約 · 登場人物 · 全体像 · 目次 |
| 1 なぜ謙虚なロボットか | `ch1_why.html` | 三つの危険 · ハイブリッド戦略 · Pi Car Xの構造 · 3段階パイプライン |
| 2 過程01 テキスト知能 | `ch2_text.html` | データ作り · 意味距離としきい値0.40 · 辞書 + AIのハイブリッド · 正解率99%の幻（裏切り） |
| 3 過程02 画像知能 | `ch3_image.html` | 文字を絵に · フォントのデータセット · 分類モデルの成績表 |
| 4 過程03 カメラ知能 | `ch4_camera.html` | 弱い・強い汚れ · 混合学習と低下曲線 · ベイズ90・70ポリシー |
| 5 過程04 音声知能 | `ch5_voice.html` | 波形とスペクトログラム · データセット1〜3番 · 成績表（48.0%） · 三感覚の融合 |
| 6 報酬で謙虚さを教える | `ch6_rl.html` | 強化学習は何が違うのか（機械学習・ニューラルネットワーク図鑑と比較） · 強化学習の基本（走るロボット） · 報酬表2種類 · 天下一知能大会 · しきい値の3D地図 · 逆発想の検証 |
| 7 仮想から実機へ | `ch7_sim2real.html` | 4つの等級 · PyGameシミュレーター · Pi Car X Sim-to-Real · データの流れ |
| 8 締めくくり · 付録 | `ch8_appendix.html` | 使い道と8週間のロードマップ · 付録のコード4つ · 技術スタックと再現性 |
| 9 自分で試す · 3D仮想走者 | `ch9_general.html` | 実習ガイド: 何を学習させるか · 準備 · 学習 · 映像とダッシュボード · 報酬を変えてみる（ソースコード `code/ch9_humanoid/`、図・映像は予想画面） |

## フォルダ

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **code/ のお知らせ** 元のノートブックにあったGoogle APIキーは、整理版からすべて削除しました。実行するには自分のキーを環境変数 `GOOGLE_API_KEY` に入れてください。

## 数字表示の原則

発表の表・図から写した値は「発表資料の値」、このページが作った実験の値は「説明用」として別に表示しました。発表12ページの要約グラフ（RandomForestが優勝表示）と最終評価の表（平均報酬1位のLogistic 0.4）が違う点は6-3に書いています。

コード実行の記録から写した値は「実際のコード基準」「コード実行」として表示しました。発表のグラフ（CNN）とアップロードされたコード（MLP）はモデルが違うため4-2に別に描き、シミュレーターの等級の境界（実行0.40・等級85%/60%）と否定文の実行例は7-1・7-2にあります。

## 著作権

キャラクター名・設定・絵の著作権はアン・サンソンにあり、許可なく使用することはできません。

---

<a id="uz"></a>

# Eshitmadim... Toʻliq boʻlmagan matn buyrugʻini yengadigan robotning mustahkamlovchi oʻrganishi va Bayes xulosasi

> Kamtarin robot laboratoriyasi · [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) taqdimot sharhi (2026-02-28 tushdan keyingi 3-sessiya, [taqdimot jadvali](https://songys.github.io/2026Langcon/schedule.html))

To'liq bo'lmagan buyruq (imloviy xato · xira belgi · pichirlash) olgan robot zoʻrlab harakat qilmasligini, ishonchi past boʻlsa soʻrashini koʻrsatuvchi loyiha noutexnik oʻquvchi uchun interaktiv sharhda 9 bob (36 ta kichik bob)da tushuntirilgan. Doktor · yordamchi Haru · Meva pashshasi tadqiqotchisi · AbaBot yetakchilik qiladi; yordamchi Sia · Moa va nashr etilmagan oila a'zolari X1~X3 ham ishtirok etadi.

- Sayt: https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html
- Toifa: www.ahnboat.xyz katalogi › **Articles & Presentations** › **Ilmiy konferensiya taqdimotlari** › AI·robot
- Ombor: https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- Shuningdek koʻring: [Mashinaviy oʻqitish modellari katalogi](https://adminmrobo.github.io/machine_learning_model_atlas/) · [Neyron tarmoq tuzilmalari katalogi](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (6-0 da mustahkamlovchi oʻrganish bilan solishtirilgan)
- Asl maʼlumot: Ahn Sangsun, «Toʻliq boʻlmagan buyruqni toʻldirish uchun mustahkamlovchi oʻrganish modelini qoʻllash», Langcon 2026 taqdimot materiali (2026-02-28 nashri)

Muallif · Ahn Sangsun (www.ahnboat.xyz) · (M-Robo kompaniyasi) rahbari

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet tilidagi variantda koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovchi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda, brauzer tili qoʻllanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda toʻgʻridan ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija

| bob | Fayllar | o‘rta bob |
|---|---|---|
| Mundarija | `index.html` | 3 qatorli xulosa · qahramonlar · katta manzara · mundarija |
| 1 Nega kamtarin robot kerak | `ch1_why.html` | Uch xavf · gibrid strategiya · Pi Car X tuzilmasi · 3 bosqichli quvur |
| 2 Bosqich 01 Matn intellekti | `ch2_text.html` | Maʼlumot yaratish · maʼno masofasi va 0.40 chegarasi · lugʻat + AI gibridi · 99% aniqlikning xayoli (xiyonat) |
| 3 Bosqich 02 Tasvir intellekti | `ch3_image.html` | Harfni rasmga aylantirish · shrift maʼlumotlar toʻplami · tasniflash modeli natijalari |
| 4 Bosqich 03 Kamera intellekti | `ch4_camera.html` | Kuchsiz va kuchli ifloslanish · aralash oʻrganish va pasayish egri chizigʻi · Bayes 90·70 siyosati |
| 5 Bosqich 04 Ovoz intellekti | `ch5_voice.html` | Toʻlqin va spektrogramma · maʼlumot toʻplami 1~3 · natija (48.0%) · uch sezgi birlashmasi |
| 6 Kamtarlikni mukofot bilan oʻrgatish | `ch6_rl.html` | Mustahkamlovchi oʻrganish nimasi bilan farq qiladi (mashinaviy oʻqitish va neyron tarmoq katalogi bilan solishtirish) · asoslari (yuguruvchi robot) · ikki mukofot jadvali · Hammadan aqlli tanlov · chegara 3D xaritasi · teskari tekshiruv |
| 7 Virtualdan realga | `ch7_sim2real.html` | Toʻrt daraja · PyGame simulyatori · Pi Car X Sim-to-Real · maʼlumot oqimi |
| 8 Xulosa · ilova | `ch8_appendix.html` | Qoʻllanish va 8 haftalik yoʻl xaritasi · toʻrtta ilova kodi · texnologik stek va takrorlanuvchanlik |
| 9 Oʻzingiz sinab koʻring · 3D virtual yuguruvchi | `ch9_general.html` | Amaliy qoʻllanma: nimani oʻqitamiz · tayyorgarlik · oʻqitish · video va panel · mukofotni oʻzgartirish (manba kod `code/ch9_humanoid/`, rasm va videolar kutilayotgan ekran) |

## Papka

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **code/ eslatmasi** Asl daftarda boʻlgan Google API kaliti toza nusxadan olib tashlangan. Ishga tushirish uchun oʻz kalitingizni `GOOGLE_API_KEY` muhit oʻzgaruvchisiga qoʻying.

## Raqamlarni belgilash tamoyili

Taqdimot jadvallari va rasmlaridan olingan qiymatlar "taqdimot materialidagi qiymat", bu sahifa tajribalari "tushuntirish uchun" deb alohida belgilangan. Taqdimot 12-sahifasidagi xulosa grafigi (RandomForest gʻolib belgisi) va yakuniy baholash jadvali (oʻrtacha mukofot boʻyicha 1-oʻrin Logistic 0.4) bir-biridan farq qilishi 6-3 da yozilgan.

Kod ishga tushirish yozuvlaridan olingan qiymatlar "haqiqiy kod asosida" va "kod ijrosi" deb belgilangan. Taqdimot grafigi (CNN) va yuklangan kod (MLP) modeli boshqa boʻlgani uchun 4-2 da alohida chizilgan; simulyatorning daraja chegaralari (ijro 0.40 · daraja 85%/60%) va inkor gapli ijro misollari 7-1·7-2 da.

## Mualliflik huquqi

Qahramonlar nomi, sozlamalari va rasmlarining mualliflik huquqi Ahn Sangsunga tegishli va ruxsatsiz ishlatilishi mumkin emas.

---

<a id="ru"></a>

# Не расслышал... Обучение с подкреплением и байесовский вывод для робота, который справляется с неполными текстовыми командами

> Лаборатория скромного робота · Разбор доклада на [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) (2026-02-28, дневная сессия 3, [расписание докладов](https://songys.github.io/2026Langcon/schedule.html))

Цикл из 9 глав (36 подразделов) с интерактивными объяснениями для неспециалистов о роботе, которого неполные команды (опечатки, размытые буквы, невнятная речь) не заставляют действовать наугад, а при низкой уверенности побуждают переспрашивать. Ведут Доктор, ассистент Хару, Исследователь-дрозофила и АбаБот, а также выступают стажёрки Сия и Моа и секретные члены команды X1–X3.

- Сайт: https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html
- Раздел: каталог www.ahnboat.xyz › **Articles & Presentations** › **Доклады на конференциях** › ИИ и роботы
- Репозиторий: https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- Смотрите также: [Атлас моделей машинного обучения](https://adminmrobo.github.io/machine_learning_model_atlas/) · [Атлас структур нейросетей](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (сравнение с обучением с подкреплением в 6-0)
- Первоисточник: Ahn Sangsun, «Применение моделирования на основе обучения с подкреплением для восполнения неполных команд», материалы доклада на Langcon 2026 (редакция от 2026-02-28)

Автор · Ан Сан Сун (www.ahnboat.xyz) · генеральный директор M-Robo

## Язык

Этот цикл доступен на корейском языке и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется переведённая версия. Если открыт адрес перевода, страница открывается как есть.
- Добавив к адресу `?lang=en`, можно сразу открыть нужный язык.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## Оглавление

| Глава | Файлы | подглава |
|---|---|---|
| Оглавление | `index.html` | Три строки · персонажи · общая картина · оглавление |
| 1 Почему скромный робот | `ch1_why.html` | Три риска · гибридная стратегия · структура Pi Car X · конвейер в три этапа |
| 2 Курс 01 Текстовый интеллект | `ch2_text.html` | Создание данных · семантическое расстояние и порог 0,40 · гибрид словарь + ИИ · иллюзия точности 99% (предательство) |
| 3 Курс 02 Визуальный интеллект | `ch3_image.html` | Буквы как картинки · набор шрифтов · отчёт модели классификации |
| 4 Курс 03 Интеллект камеры | `ch4_camera.html` | Слабое и сильное загрязнение · обучение на смеси и кривая падения · байесовская политика 90·70 |
| 5 Курс 04 Голосовой интеллект | `ch5_voice.html` | Волна и спектрограмма · наборы данных 1–3 · отчёт (48,0%) · слияние трёх чувств |
| 6 Учим скромности наградами | `ch6_rl.html` | Чем отличается обучение с подкреплением (сравнение с атласами машинного обучения и нейросетей) · основы обучения с подкреплением (бегущий робот) · две таблицы наград · турнир «Умнейший в мире» · 3D-карта порога · проверка «наоборот» |
| 7 От виртуального к реальному | `ch7_sim2real.html` | Четыре класса · симулятор PyGame · Sim-to-Real Pi Car X · поток данных |
| 8 Заключение · приложения | `ch8_appendix.html` | Применение и 8-недельная дорожная карта · четыре приложения с кодом · технологический стек и воспроизводимость |
| 9 Попробуйте сами · 3D-бегун-виртуал | `ch9_general.html` | Практическое руководство: что обучаем · подготовка · обучение · видео и панель · меняем награды (исходный код `code/ch9_humanoid/`, картинки и видео — ожидаемые экраны) |

## Папка

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **Примечание к code/** Ключ Google API, бывший в исходных ноутбуках, из очищенной версии удалён. Для запуска вставьте свой ключ в переменную окружения `GOOGLE_API_KEY`.

## Принцип обозначения чисел

Значения из таблиц и рисунков доклада отмечены как «значения из материалов доклада», а экспериментальные значения этой страницы — как «для пояснения». Различие между сводным графиком доклада (слайд 12, победитель RandomForest) и итоговой таблицей оценок (средняя награда, 1-е место Logistic 0,4) описано в 6-3.

Значения, взятые из журнала выполнения кода, помечены как «по коду» и «выполнение кода». График доклада (CNN) и загруженный код (MLP) — разные модели, поэтому в 4-2 они нарисованы отдельно. Границы классов симулятора (порог 0,40 · классы 85%/60%) и пример отрицательной формулировки — в 7-1 и 7-2.

## Авторское право

Авторские права на имена персонажей, их описания и изображения принадлежат Ан Сан Суну. Без разрешения их использовать нельзя.

---

<a id="vi"></a>

# Xin lỗi, tôi nghe chưa rõ... Học tăng cường và suy luận Bayes của robot vượt qua lệnh văn bản không hoàn chỉnh

> Phòng thí nghiệm robot khiêm tốn · Giải thích bài trình bày [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) (2026-02-28 phiên chiều 3, [Lịch trình](https://songys.github.io/2026Langcon/schedule.html))

Dự án làm cho robot nhận lệnh không hoàn chỉnh (lỗi chính tả · chữ mờ · lí nhí) không cố di chuyển miễn cưỡng mà hỏi lại khi độ tin cậy thấp, được trình bày qua 9 chương giải thích tương tác (36 mục) dành cho người không chuyên. Tiến sĩ · trợ lý Haru · nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt, cùng thực tập sinh Sia · Moa và các nhân vật X1~X3 chưa công bố.

- Trang: https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html
- Phân loại: danh mục www.ahnboat.xyz › **Articles & Presentations** › **Bài trình bày hội nghị** › AI·Robot
- Kho mã: https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- Xem thêm: [Sách tra mô hình học máy](https://adminmrobo.github.io/machine_learning_model_atlas/) · [Sách tra cấu trúc mạng nơ-ron](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (so sánh học tăng cường ở 6-0)
- Tài liệu gốc: Ahn Sangsun, 「Ứng dụng mô hình hóa học tăng cường để bổ sung lệnh không hoàn chỉnh」, tài liệu trình bày Langcon 2026 (bản 2026-02-28)

Biên soạn · Ahn Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo

## Ngôn ngữ

Chương trình này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là một ngôn ngữ được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## Mục lục

| Chương | Tệp | Mục nhỏ |
|---|---|---|
| Mục lục | `index.html` | Tóm tắt 3 dòng · Nhân vật · Bức tranh tổng thể · Mục lục |
| 1 Vì sao robot phải khiêm tốn | `ch1_why.html` | Ba rủi ro · Chiến lược lai · Cấu trúc Pi Car X · Pipeline 3 bước |
| 2 Khóa 01 Trí tuệ văn bản | `ch2_text.html` | Tạo dữ liệu · Khoảng cách ngữ nghĩa và ngưỡng 0.40 · Lai từ điển + AI · Ảo tưởng độ chính xác 99% (phản bội) |
| 3 Khóa 02 Trí tuệ hình ảnh | `ch3_image.html` | Biến chữ thành hình · Bộ dữ liệu font · Bảng điểm mô hình phân loại |
| 4 Khóa 03 Trí tuệ camera | `ch4_camera.html` | Nhiễm bẩn nhẹ·nặng · Học trộn và đường suy giảm · Chính sách Bayes 90·70 |
| 5 Khóa 04 Trí tuệ âm thanh | `ch5_voice.html` | Sóng âm và phổ · Bộ dữ liệu 1~3 · Bảng điểm (48.0%) · Gộp ba cảm biến |
| 6 Dạy sự khiêm tốn bằng phần thưởng | `ch6_rl.html` | Học tăng cường khác gì (so sánh với sách tra học máy·mạng nơ-ron) · Cơ bản học tăng cường (robot chạy) · Hai bảng phần thưởng · Đại hội trí tuệ thiên hạ đệ nhất · Bản đồ 3D ngưỡng · Kiểm chứng ngược |
| 7 Từ ảo đến thật | `ch7_sim2real.html` | Bốn hạng · Mô phỏng PyGame · Sim-to-Real Pi Car X · Luồng dữ liệu |
| 8 Kết · phụ lục | `ch8_appendix.html` | Ứng dụng và lộ trình 8 tuần · Bốn đoạn mã phụ lục · Ngăn xếp kỹ thuật và khả năng tái lập |
| 9 Tự thử · vận động viên ảo 3D | `ch9_general.html` | Hướng dẫn thực hành: học cái gì · chuẩn bị · huấn luyện · video và bảng điều khiển · thử đổi phần thưởng (mã nguồn `code/ch9_humanoid/`, hình·video là màn hình dự kiến) |

## Thư mục

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **Lưu ý code/** Khóa API Google có trong notebook gốc đã được xóa khỏi bản tổng hợp. Để chạy, hãy đặt khóa của bạn vào biến môi trường `GOOGLE_API_KEY`.

## Nguyên tắc hiển thị số

Giá trị lấy từ bảng và hình của bài trình bày được ghi là "giá trị bài trình bày", còn giá trị thí nghiệm do trang này tạo ra được ghi riêng là "minh họa". Sự khác nhau giữa biểu đồ tóm tắt slide 12 (đánh dấu RandomForest thắng) và bảng đánh giá cuối (phần thưởng trung bình cao nhất Logistic 0.4) được ghi ở 6-3.

Giá trị lấy từ nhật ký chạy mã được ghi là "theo mã thực tế" · "chạy mã". Biểu đồ bài trình bày (CNN) và mã đã tải lên (MLP) khác mô hình nên được vẽ riêng ở 4-2; ngưỡng hạng của mô phỏng (chạy 0.40 · hạng 85%/60%) và các ví dụ phủ định được nêu ở 7-1·7-2.

## Bản quyền

Tên nhân vật, thiết lập và hình vẽ thuộc bản quyền của Ahn Sangsun, không được sử dụng khi chưa có sự cho phép.

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Eshitmadim... Toʻliq boʻlmagan matn buyrugʻini yengadigan robotning mustahkamlovchi oʻrganishi va Bayes xulosasi

> Kamtarin robot laboratoriyasi · [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) taqdimot sharhi (2026-02-28 tushdan keyingi 3-sessiya, [taqdimot jadvali](https://songys.github.io/2026Langcon/schedule.html))

To'liq bo'lmagan buyruq (imloviy xato · xira belgi · pichirlash) olgan robot zoʻrlab harakat qilmasligini, ishonchi past boʻlsa soʻrashini koʻrsatuvchi loyiha noutexnik oʻquvchi uchun interaktiv sharhda 9 bob (36 ta kichik bob)da tushuntirilgan. Doktor · yordamchi Haru · Meva pashshasi tadqiqotchisi · AbaBot yetakchilik qiladi; yordamchi Sia · Moa va nashr etilmagan oila a'zolari X1~X3 ham ishtirok etadi.

- Sayt: https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html
- Toifa: www.ahnboat.xyz katalogi › **Articles & Presentations** › **Ilmiy konferensiya taqdimotlari** › AI·robot
- Ombor: https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- Shuningdek koʻring: [Mashinaviy oʻqitish modellari katalogi](https://adminmrobo.github.io/machine_learning_model_atlas/) · [Neyron tarmoq tuzilmalari katalogi](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (6-0 da mustahkamlovchi oʻrganish bilan solishtirilgan)
- Asl maʼlumot: Ahn Sangsun, «Toʻliq boʻlmagan buyruqni toʻldirish uchun mustahkamlovchi oʻrganish modelini qoʻllash», Langcon 2026 taqdimot materiali (2026-02-28 nashri)

Muallif · Ahn Sangsun (www.ahnboat.xyz) · (M-Robo kompaniyasi) rahbari

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet tilidagi variantda koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovchi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda, brauzer tili qoʻllanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda toʻgʻridan ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija

| bob | Fayllar | o‘rta bob |
|---|---|---|
| Mundarija | `index.html` | 3 qatorli xulosa · qahramonlar · katta manzara · mundarija |
| 1 Nega kamtarin robot kerak | `ch1_why.html` | Uch xavf · gibrid strategiya · Pi Car X tuzilmasi · 3 bosqichli quvur |
| 2 Bosqich 01 Matn intellekti | `ch2_text.html` | Maʼlumot yaratish · maʼno masofasi va 0.40 chegarasi · lugʻat + AI gibridi · 99% aniqlikning xayoli (xiyonat) |
| 3 Bosqich 02 Tasvir intellekti | `ch3_image.html` | Harfni rasmga aylantirish · shrift maʼlumotlar toʻplami · tasniflash modeli natijalari |
| 4 Bosqich 03 Kamera intellekti | `ch4_camera.html` | Kuchsiz va kuchli ifloslanish · aralash oʻrganish va pasayish egri chizigʻi · Bayes 90·70 siyosati |
| 5 Bosqich 04 Ovoz intellekti | `ch5_voice.html` | Toʻlqin va spektrogramma · maʼlumot toʻplami 1~3 · natija (48.0%) · uch sezgi birlashmasi |
| 6 Kamtarlikni mukofot bilan oʻrgatish | `ch6_rl.html` | Mustahkamlovchi oʻrganish nimasi bilan farq qiladi (mashinaviy oʻqitish va neyron tarmoq katalogi bilan solishtirish) · asoslari (yuguruvchi robot) · ikki mukofot jadvali · Hammadan aqlli tanlov · chegara 3D xaritasi · teskari tekshiruv |
| 7 Virtualdan realga | `ch7_sim2real.html` | Toʻrt daraja · PyGame simulyatori · Pi Car X Sim-to-Real · maʼlumot oqimi |
| 8 Xulosa · ilova | `ch8_appendix.html` | Qoʻllanish va 8 haftalik yoʻl xaritasi · toʻrtta ilova kodi · texnologik stek va takrorlanuvchanlik |
| 9 Oʻzingiz sinab koʻring · 3D virtual yuguruvchi | `ch9_general.html` | Amaliy qoʻllanma: nimani oʻqitamiz · tayyorgarlik · oʻqitish · video va panel · mukofotni oʻzgartirish (manba kod `code/ch9_humanoid/`, rasm va videolar kutilayotgan ekran) |

## Papka

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **code/ eslatmasi** Asl daftarda boʻlgan Google API kaliti toza nusxadan olib tashlangan. Ishga tushirish uchun oʻz kalitingizni `GOOGLE_API_KEY` muhit oʻzgaruvchisiga qoʻying.

## Raqamlarni belgilash tamoyili

Taqdimot jadvallari va rasmlaridan olingan qiymatlar "taqdimot materialidagi qiymat", bu sahifa tajribalari "tushuntirish uchun" deb alohida belgilangan. Taqdimot 12-sahifasidagi xulosa grafigi (RandomForest gʻolib belgisi) va yakuniy baholash jadvali (oʻrtacha mukofot boʻyicha 1-oʻrin Logistic 0.4) bir-biridan farq qilishi 6-3 da yozilgan.

Kod ishga tushirish yozuvlaridan olingan qiymatlar "haqiqiy kod asosida" va "kod ijrosi" deb belgilangan. Taqdimot grafigi (CNN) va yuklangan kod (MLP) modeli boshqa boʻlgani uchun 4-2 da alohida chizilgan; simulyatorning daraja chegaralari (ijro 0.40 · daraja 85%/60%) va inkor gapli ijro misollari 7-1·7-2 da.

## Mualliflik huquqi

Qahramonlar nomi, sozlamalari va rasmlarining mualliflik huquqi Ahn Sangsunga tegishli va ruxsatsiz ishlatilishi mumkin emas.

---

<a id="en"></a>

# I didn't quite catch that... Reinforcement learning and Bayesian inference for robots that overcome incomplete text commands

> Humble Robot Lab · commentary on [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) (2026-02-28 afternoon session 3, [schedule](https://songys.github.io/2026Langcon/schedule.html))

A project in which a robot that receives imperfect commands (typos, blurry characters, mumbling) asks a question when its confidence is low instead of forcing its way ahead, presented as an interactive commentary of 9 chapters (36 minor chapters) for non-specialist readers. The Doctor, assistant Haru, the Fruit Fly Researcher, and AbaBot guide the reader, with Intern Sia, Moa, and the unreleased X1–X3 also appearing.

- Site: https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html
- Category: www.ahnboat.xyz catalog › **Articles & Presentations** › **Conference presentations** › AI·Robotics
- Repository: https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- See also: [Machine learning model atlas](https://adminmrobo.github.io/machine_learning_model_atlas/) · [Neural network atlas](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (compared with reinforcement learning in 6-0)
- Original source: Ahn Sangsun, "Applying reinforcement-learning modeling to complement incomplete commands", Langcon 2026 presentation materials (2026-02-28 edition)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc.

## Language

This series is available in the original Korean and in six foreign-language editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: when you first visit the Korean page, if your browser language is supported, you're moved to that language edition. If you enter through a translated address, it opens as is.
- Append `?lang=en` (or similar) to the address to open it directly in that language.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Chapter | Files | Number |
|---|---|---|
| Contents | `index.html` | Three-line summary · cast · big picture · contents |
| 1 Why a humble robot? | `ch1_why.html` | Three risks · hybrid strategy · Pi Car X structure · 3-stage pipeline |
| 2 Course 01 Text intelligence | `ch2_text.html` | Building data · semantic distance and the 0.40 threshold · dictionary + AI hybrid · the illusion of 99% accuracy (betrayal) |
| 3 Course 02 Image intelligence | `ch3_image.html` | Turning text into images · font dataset · classification model scorecard |
| 4 Course 03 Camera intelligence | `ch4_camera.html` | Weak and heavy contamination · mixed training and the drop curve · Bayesian 90·70 policy |
| 5 Course 04 Voice intelligence | `ch5_voice.html` | Waveforms and spectrograms · datasets 1–3 · scorecard (48.0%) · three-sense fusion |
| 6 Teaching humility with rewards | `ch6_rl.html` | How reinforcement learning is different (compared with the machine-learning and neural-network atlases) · RL basics (the running robot) · two reward tables · the World's No. 1 Intelligence Contest · 3D map of thresholds · reverse-thinking verification |
| 7 From virtual to physical | `ch7_sim2real.html` | Four grades · PyGame simulator · Pi Car X Sim-to-Real · data flow |
| 8 Closing · appendix | `ch8_appendix.html` | Applications and 8-week roadmap · four appendix code files · technology stack and reproducibility |
| 9 Try it yourself · 3D virtual runner | `ch9_general.html` | Practice guide: what to train · preparation · training · videos and dashboard · changing rewards (source code `code/ch9_humanoid/`; images and videos are expected screens) |

## Folders

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **code/ notice** The Google API key that was in the original notebooks has been removed from the cleaned-up version. To run it, set your own key in the environment variable `GOOGLE_API_KEY`.

## Principles for numbers

Values taken from the presentation's tables and figures are labeled "presentation value", and experimental values this page produced are labeled "illustrative" separately. The differences between the presentation's summary graph on slide 12 (RandomForest marked as winner) and the final evaluation table (average reward top: Logistic 0.4) are noted in 6-3.

Values taken from code execution logs are labeled "actual code basis" and "code run". The presentation's graph (CNN) and the uploaded code (MLP) use different models, so they are drawn separately in 4-2; the simulator's grade boundaries (run 0.40 · grade 85%/60%) and examples of negative-sentence execution are in 7-1 and 7-2.

## Copyright

The copyright in the character names, settings, and drawings belongs to Ahn Sangsun and may not be used without permission.

---

<a id="zh"></a>

# 没听清楚……克服不完整文字指令的机器人的强化学习与贝叶斯推断

> 谦逊的机器人实验室 · [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) 发表解说 (2026-02-28 下午场次3，[发表日程](https://songys.github.io/2026Langcon/schedule.html))

本项目将接收到不完整指令（错字 · 模糊的文字 · 含糊的发音）的机器人，设计为不硬行动作，而在把握不足时主动追问，并以面向非专业读者的交互式解说分为9章（36个中章节）呈现。由博士 · 助手小哈 · 果蝇研究员 · 算盘宝主持，实习生西娅 · 茉雅以及未公开的伙伴X1~X3也会登场。

- 网站：https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html
- 分类：www.ahnboat.xyz 目录 › **Articles & Presentations** › **学术会议发表** › AI·机器人
- 仓库：https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- 延伸阅读：[机器学习模型图鉴](https://adminmrobo.github.io/machine_learning_model_atlas/) · [神经网络结构图鉴](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)（在6-0中与强化学习比较）
- 原始资料：安相善，「用于弥补不完整指令的强化学习建模应用方案」，Langcon 2026发表资料（2026-02-28版）

撰稿 · 安相善 (www.ahnboat.xyz) · M-Robo 公司CEO

## 语言

本系列提供韩语原版及6种外语版本。

- 选择方法：在页面最上方菜单的🌐语言选择框或右下角的🌐横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，会切换到对应语言版。若以翻译版地址进入则直接打开。
- 在网址末尾加上`?lang=en`等即可直接以该语言打开。
- 语言版文件名格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## 目录

| 章 | 文件 | 中章节 |
|---|---|---|
| 目录 | `index.html` | 3行摘要 · 登场人物 · 全景图 · 目录 |
| 1 为什么要谦逊的机器人 | `ch1_why.html` | 三种风险 · 混合策略 · Pi Car X结构 · 3步流水线 |
| 2 过程01 文字智能 | `ch2_text.html` | 数据制作 · 语义距离与阈值0.40 · 词典 + AI混合 · 准确率99%的幻象（背叛） |
| 3 过程02 图像智能 | `ch3_image.html` | 把文字变成图像 · 字体数据集 · 分类模型成绩单 |
| 4 过程03 相机智能 | `ch4_camera.html` | 轻度·重度污染 · 混合学习与下降曲线 · 贝叶斯90·70策略 |
| 5 过程04 语音智能 | `ch5_voice.html` | 波形与频谱图 · 数据集1~3号 · 成绩单（48.0%）· 三种感官融合 |
| 6 用奖励教会谦逊 | `ch6_rl.html` | 强化学习有何不同（与机器学习·神经网络图鉴比较）· 强化学习基础（奔跑的机器人）· 两套奖励表 · 天下第一智能大赛 · 阈值3D地图 · 反向验证 |
| 7 从虚拟到实体 | `ch7_sim2real.html` | 四个等级 · PyGame仿真器 · Pi Car X Sim-to-Real · 数据流 |
| 8 结语 · 附录 | `ch8_appendix.html` | 用途与8周路线图 · 附录代码四个 · 技术栈与可复现性 |
| 9 亲自动手 · 3D虚拟跑者 | `ch9_general.html` | 实践指南：学习什么 · 准备 · 学习 · 视频与仪表盘 · 改变奖励（源代码`code/ch9_humanoid/`，图像·视频为预期画面） |

## 文件夹

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **code/ 注意** 原始笔记本中的Google API密钥已全部从整理版中删除。运行时请以环境变量`GOOGLE_API_KEY`填入您自己的密钥。

## 数字标示原则

从发表表格·图中取得的数值标为"发表资料数值"，本页制作的实验数值标为"说明用"。发表第12页摘要图（标示RandomForest获胜）与最终评估表（平均奖励第1名Logistic 0.4）不一致之处已在6-3中说明。

从代码运行记录取得的数值标为"实际代码基准"·"代码运行"。发表图（CNN）与上传代码（MLP）模型不同，因此在4-2中另行绘制；仿真器的等级边界（运行0.40 · 等级85%/60%）与否定句运行案例见7-1·7-2。

## 版权

角色名称、设定与图像的版权归安相善所有，未经许可不得使用。

---

<a id="ja"></a>

# Sorry, I didn't catch that... Reinforcement learning and Bayesian inference for a robot that overcomes incomplete text commands

> 謙虚なロボット研究室 · [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) 発表解説（2026-02-28 午後セッション3、[発表日程](https://songys.github.io/2026Langcon/schedule.html)）

不完全な命令（誤字・かすれた文字・つぶやき）を受けたロボットが、無理に動かず、確信が低ければ聞き返すよう作られたプロジェクトを、非専門の読者向けのインタラクティブ解説9章（中章36項目）で解きほぐしました。博士・助手のハル・ショウジョウバエ研究員・アバボットが進行し、インターンのシア・モアと未公開の仲間X1〜X3も登場します。

- サイト: https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html
- 分類: www.ahnboat.xyz カタログ › **Articles & Presentations** › **学術大会発表** › AI・ロボット
- リポジトリ: https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- あわせて見る: [機械学習モデル図鑑](https://adminmrobo.github.io/machine_learning_model_atlas/) · [ニューラルネットワーク構造図鑑](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)（6-0で強化学習と比較）
- 原資料: アン・サンソン、「不完全な命令を補うための強化学習モデリング適用案」、Langcon 2026 発表資料（2026-02-28版）

執筆 · アン・サンソン（www.ahnboat.xyz）· (株)M-Robo 代表

## 言語

このシリーズは韓国語の原本と外国語版6言語で見ることができます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ったとき、ブラウザの言語が対応言語であればその言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語でそのまま開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## 目次

| 章 | ファイル | 中チャプター |
|---|---|---|
| 目次 | `index.html` | 3行要約 · 登場人物 · 全体像 · 目次 |
| 1 なぜ謙虚なロボットか | `ch1_why.html` | 三つの危険 · ハイブリッド戦略 · Pi Car Xの構造 · 3段階パイプライン |
| 2 過程01 テキスト知能 | `ch2_text.html` | データ作り · 意味距離としきい値0.40 · 辞書 + AIのハイブリッド · 正解率99%の幻（裏切り） |
| 3 過程02 画像知能 | `ch3_image.html` | 文字を絵に · フォントのデータセット · 分類モデルの成績表 |
| 4 過程03 カメラ知能 | `ch4_camera.html` | 弱い・強い汚れ · 混合学習と低下曲線 · ベイズ90・70ポリシー |
| 5 過程04 音声知能 | `ch5_voice.html` | 波形とスペクトログラム · データセット1〜3番 · 成績表（48.0%） · 三感覚の融合 |
| 6 報酬で謙虚さを教える | `ch6_rl.html` | 強化学習は何が違うのか（機械学習・ニューラルネットワーク図鑑と比較） · 強化学習の基本（走るロボット） · 報酬表2種類 · 天下一知能大会 · しきい値の3D地図 · 逆発想の検証 |
| 7 仮想から実機へ | `ch7_sim2real.html` | 4つの等級 · PyGameシミュレーター · Pi Car X Sim-to-Real · データの流れ |
| 8 締めくくり · 付録 | `ch8_appendix.html` | 使い道と8週間のロードマップ · 付録のコード4つ · 技術スタックと再現性 |
| 9 自分で試す · 3D仮想走者 | `ch9_general.html` | 実習ガイド: 何を学習させるか · 準備 · 学習 · 映像とダッシュボード · 報酬を変えてみる（ソースコード `code/ch9_humanoid/`、図・映像は予想画面） |

## フォルダ

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **code/ のお知らせ** 元のノートブックにあったGoogle APIキーは、整理版からすべて削除しました。実行するには自分のキーを環境変数 `GOOGLE_API_KEY` に入れてください。

## 数字表示の原則

発表の表・図から写した値は「発表資料の値」、このページが作った実験の値は「説明用」として別に表示しました。発表12ページの要約グラフ（RandomForestが優勝表示）と最終評価の表（平均報酬1位のLogistic 0.4）が違う点は6-3に書いています。

コード実行の記録から写した値は「実際のコード基準」「コード実行」として表示しました。発表のグラフ（CNN）とアップロードされたコード（MLP）はモデルが違うため4-2に別に描き、シミュレーターの等級の境界（実行0.40・等級85%/60%）と否定文の実行例は7-1・7-2にあります。

## 著作権

キャラクター名・設定・絵の著作権はアン・サンソンにあり、許可なく使用することはできません。

---

<a id="uz"></a>

# Eshitmadim... Toʻliq boʻlmagan matn buyrugʻini yengadigan robotning mustahkamlovchi oʻrganishi va Bayes xulosasi

> Kamtarin robot laboratoriyasi · [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) taqdimot sharhi (2026-02-28 tushdan keyingi 3-sessiya, [taqdimot jadvali](https://songys.github.io/2026Langcon/schedule.html))

To'liq bo'lmagan buyruq (imloviy xato · xira belgi · pichirlash) olgan robot zoʻrlab harakat qilmasligini, ishonchi past boʻlsa soʻrashini koʻrsatuvchi loyiha noutexnik oʻquvchi uchun interaktiv sharhda 9 bob (36 ta kichik bob)da tushuntirilgan. Doktor · yordamchi Haru · Meva pashshasi tadqiqotchisi · AbaBot yetakchilik qiladi; yordamchi Sia · Moa va nashr etilmagan oila a'zolari X1~X3 ham ishtirok etadi.

- Sayt: https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html
- Toifa: www.ahnboat.xyz katalogi › **Articles & Presentations** › **Ilmiy konferensiya taqdimotlari** › AI·robot
- Ombor: https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- Shuningdek koʻring: [Mashinaviy oʻqitish modellari katalogi](https://adminmrobo.github.io/machine_learning_model_atlas/) · [Neyron tarmoq tuzilmalari katalogi](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (6-0 da mustahkamlovchi oʻrganish bilan solishtirilgan)
- Asl maʼlumot: Ahn Sangsun, «Toʻliq boʻlmagan buyruqni toʻldirish uchun mustahkamlovchi oʻrganish modelini qoʻllash», Langcon 2026 taqdimot materiali (2026-02-28 nashri)

Muallif · Ahn Sangsun (www.ahnboat.xyz) · (M-Robo kompaniyasi) rahbari

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet tilidagi variantda koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovchi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda, brauzer tili qoʻllanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda toʻgʻridan ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija

| bob | Fayllar | o‘rta bob |
|---|---|---|
| Mundarija | `index.html` | 3 qatorli xulosa · qahramonlar · katta manzara · mundarija |
| 1 Nega kamtarin robot kerak | `ch1_why.html` | Uch xavf · gibrid strategiya · Pi Car X tuzilmasi · 3 bosqichli quvur |
| 2 Bosqich 01 Matn intellekti | `ch2_text.html` | Maʼlumot yaratish · maʼno masofasi va 0.40 chegarasi · lugʻat + AI gibridi · 99% aniqlikning xayoli (xiyonat) |
| 3 Bosqich 02 Tasvir intellekti | `ch3_image.html` | Harfni rasmga aylantirish · shrift maʼlumotlar toʻplami · tasniflash modeli natijalari |
| 4 Bosqich 03 Kamera intellekti | `ch4_camera.html` | Kuchsiz va kuchli ifloslanish · aralash oʻrganish va pasayish egri chizigʻi · Bayes 90·70 siyosati |
| 5 Bosqich 04 Ovoz intellekti | `ch5_voice.html` | Toʻlqin va spektrogramma · maʼlumot toʻplami 1~3 · natija (48.0%) · uch sezgi birlashmasi |
| 6 Kamtarlikni mukofot bilan oʻrgatish | `ch6_rl.html` | Mustahkamlovchi oʻrganish nimasi bilan farq qiladi (mashinaviy oʻqitish va neyron tarmoq katalogi bilan solishtirish) · asoslari (yuguruvchi robot) · ikki mukofot jadvali · Hammadan aqlli tanlov · chegara 3D xaritasi · teskari tekshiruv |
| 7 Virtualdan realga | `ch7_sim2real.html` | Toʻrt daraja · PyGame simulyatori · Pi Car X Sim-to-Real · maʼlumot oqimi |
| 8 Xulosa · ilova | `ch8_appendix.html` | Qoʻllanish va 8 haftalik yoʻl xaritasi · toʻrtta ilova kodi · texnologik stek va takrorlanuvchanlik |
| 9 Oʻzingiz sinab koʻring · 3D virtual yuguruvchi | `ch9_general.html` | Amaliy qoʻllanma: nimani oʻqitamiz · tayyorgarlik · oʻqitish · video va panel · mukofotni oʻzgartirish (manba kod `code/ch9_humanoid/`, rasm va videolar kutilayotgan ekran) |

## Papka

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **code/ eslatmasi** Asl daftarda boʻlgan Google API kaliti toza nusxadan olib tashlangan. Ishga tushirish uchun oʻz kalitingizni `GOOGLE_API_KEY` muhit oʻzgaruvchisiga qoʻying.

## Raqamlarni belgilash tamoyili

Taqdimot jadvallari va rasmlaridan olingan qiymatlar "taqdimot materialidagi qiymat", bu sahifa tajribalari "tushuntirish uchun" deb alohida belgilangan. Taqdimot 12-sahifasidagi xulosa grafigi (RandomForest gʻolib belgisi) va yakuniy baholash jadvali (oʻrtacha mukofot boʻyicha 1-oʻrin Logistic 0.4) bir-biridan farq qilishi 6-3 da yozilgan.

Kod ishga tushirish yozuvlaridan olingan qiymatlar "haqiqiy kod asosida" va "kod ijrosi" deb belgilangan. Taqdimot grafigi (CNN) va yuklangan kod (MLP) modeli boshqa boʻlgani uchun 4-2 da alohida chizilgan; simulyatorning daraja chegaralari (ijro 0.40 · daraja 85%/60%) va inkor gapli ijro misollari 7-1·7-2 da.

## Mualliflik huquqi

Qahramonlar nomi, sozlamalari va rasmlarining mualliflik huquqi Ahn Sangsunga tegishli va ruxsatsiz ishlatilishi mumkin emas.

---

<a id="ru"></a>

# Не расслышал... Обучение с подкреплением и байесовский вывод для робота, который справляется с неполными текстовыми командами

> Лаборатория скромного робота · Разбор доклада на [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) (2026-02-28, дневная сессия 3, [расписание докладов](https://songys.github.io/2026Langcon/schedule.html))

Цикл из 9 глав (36 подразделов) с интерактивными объяснениями для неспециалистов о роботе, которого неполные команды (опечатки, размытые буквы, невнятная речь) не заставляют действовать наугад, а при низкой уверенности побуждают переспрашивать. Ведут Доктор, ассистент Хару, Исследователь-дрозофила и АбаБот, а также выступают стажёрки Сия и Моа и секретные члены команды X1–X3.

- Сайт: https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html
- Раздел: каталог www.ahnboat.xyz › **Articles & Presentations** › **Доклады на конференциях** › ИИ и роботы
- Репозиторий: https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- Смотрите также: [Атлас моделей машинного обучения](https://adminmrobo.github.io/machine_learning_model_atlas/) · [Атлас структур нейросетей](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (сравнение с обучением с подкреплением в 6-0)
- Первоисточник: Ahn Sangsun, «Применение моделирования на основе обучения с подкреплением для восполнения неполных команд», материалы доклада на Langcon 2026 (редакция от 2026-02-28)

Автор · Ан Сан Сун (www.ahnboat.xyz) · генеральный директор M-Robo

## Язык

Этот цикл доступен на корейском языке и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется переведённая версия. Если открыт адрес перевода, страница открывается как есть.
- Добавив к адресу `?lang=en`, можно сразу открыть нужный язык.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## Оглавление

| Глава | Файлы | подглава |
|---|---|---|
| Оглавление | `index.html` | Три строки · персонажи · общая картина · оглавление |
| 1 Почему скромный робот | `ch1_why.html` | Три риска · гибридная стратегия · структура Pi Car X · конвейер в три этапа |
| 2 Курс 01 Текстовый интеллект | `ch2_text.html` | Создание данных · семантическое расстояние и порог 0,40 · гибрид словарь + ИИ · иллюзия точности 99% (предательство) |
| 3 Курс 02 Визуальный интеллект | `ch3_image.html` | Буквы как картинки · набор шрифтов · отчёт модели классификации |
| 4 Курс 03 Интеллект камеры | `ch4_camera.html` | Слабое и сильное загрязнение · обучение на смеси и кривая падения · байесовская политика 90·70 |
| 5 Курс 04 Голосовой интеллект | `ch5_voice.html` | Волна и спектрограмма · наборы данных 1–3 · отчёт (48,0%) · слияние трёх чувств |
| 6 Учим скромности наградами | `ch6_rl.html` | Чем отличается обучение с подкреплением (сравнение с атласами машинного обучения и нейросетей) · основы обучения с подкреплением (бегущий робот) · две таблицы наград · турнир «Умнейший в мире» · 3D-карта порога · проверка «наоборот» |
| 7 От виртуального к реальному | `ch7_sim2real.html` | Четыре класса · симулятор PyGame · Sim-to-Real Pi Car X · поток данных |
| 8 Заключение · приложения | `ch8_appendix.html` | Применение и 8-недельная дорожная карта · четыре приложения с кодом · технологический стек и воспроизводимость |
| 9 Попробуйте сами · 3D-бегун-виртуал | `ch9_general.html` | Практическое руководство: что обучаем · подготовка · обучение · видео и панель · меняем награды (исходный код `code/ch9_humanoid/`, картинки и видео — ожидаемые экраны) |

## Папка

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **Примечание к code/** Ключ Google API, бывший в исходных ноутбуках, из очищенной версии удалён. Для запуска вставьте свой ключ в переменную окружения `GOOGLE_API_KEY`.

## Принцип обозначения чисел

Значения из таблиц и рисунков доклада отмечены как «значения из материалов доклада», а экспериментальные значения этой страницы — как «для пояснения». Различие между сводным графиком доклада (слайд 12, победитель RandomForest) и итоговой таблицей оценок (средняя награда, 1-е место Logistic 0,4) описано в 6-3.

Значения, взятые из журнала выполнения кода, помечены как «по коду» и «выполнение кода». График доклада (CNN) и загруженный код (MLP) — разные модели, поэтому в 4-2 они нарисованы отдельно. Границы классов симулятора (порог 0,40 · классы 85%/60%) и пример отрицательной формулировки — в 7-1 и 7-2.

## Авторское право

Авторские права на имена персонажей, их описания и изображения принадлежат Ан Сан Суну. Без разрешения их использовать нельзя.

---

<a id="vi"></a>

# Xin lỗi, tôi nghe chưa rõ... Học tăng cường và suy luận Bayes của robot vượt qua lệnh văn bản không hoàn chỉnh

> Phòng thí nghiệm robot khiêm tốn · Giải thích bài trình bày [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) (2026-02-28 phiên chiều 3, [Lịch trình](https://songys.github.io/2026Langcon/schedule.html))

Dự án làm cho robot nhận lệnh không hoàn chỉnh (lỗi chính tả · chữ mờ · lí nhí) không cố di chuyển miễn cưỡng mà hỏi lại khi độ tin cậy thấp, được trình bày qua 9 chương giải thích tương tác (36 mục) dành cho người không chuyên. Tiến sĩ · trợ lý Haru · nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt, cùng thực tập sinh Sia · Moa và các nhân vật X1~X3 chưa công bố.

- Trang: https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html
- Phân loại: danh mục www.ahnboat.xyz › **Articles & Presentations** › **Bài trình bày hội nghị** › AI·Robot
- Kho mã: https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- Xem thêm: [Sách tra mô hình học máy](https://adminmrobo.github.io/machine_learning_model_atlas/) · [Sách tra cấu trúc mạng nơ-ron](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (so sánh học tăng cường ở 6-0)
- Tài liệu gốc: Ahn Sangsun, 「Ứng dụng mô hình hóa học tăng cường để bổ sung lệnh không hoàn chỉnh」, tài liệu trình bày Langcon 2026 (bản 2026-02-28)

Biên soạn · Ahn Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo

## Ngôn ngữ

Chương trình này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là một ngôn ngữ được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## Mục lục

| Chương | Tệp | Mục nhỏ |
|---|---|---|
| Mục lục | `index.html` | Tóm tắt 3 dòng · Nhân vật · Bức tranh tổng thể · Mục lục |
| 1 Vì sao robot phải khiêm tốn | `ch1_why.html` | Ba rủi ro · Chiến lược lai · Cấu trúc Pi Car X · Pipeline 3 bước |
| 2 Khóa 01 Trí tuệ văn bản | `ch2_text.html` | Tạo dữ liệu · Khoảng cách ngữ nghĩa và ngưỡng 0.40 · Lai từ điển + AI · Ảo tưởng độ chính xác 99% (phản bội) |
| 3 Khóa 02 Trí tuệ hình ảnh | `ch3_image.html` | Biến chữ thành hình · Bộ dữ liệu font · Bảng điểm mô hình phân loại |
| 4 Khóa 03 Trí tuệ camera | `ch4_camera.html` | Nhiễm bẩn nhẹ·nặng · Học trộn và đường suy giảm · Chính sách Bayes 90·70 |
| 5 Khóa 04 Trí tuệ âm thanh | `ch5_voice.html` | Sóng âm và phổ · Bộ dữ liệu 1~3 · Bảng điểm (48.0%) · Gộp ba cảm biến |
| 6 Dạy sự khiêm tốn bằng phần thưởng | `ch6_rl.html` | Học tăng cường khác gì (so sánh với sách tra học máy·mạng nơ-ron) · Cơ bản học tăng cường (robot chạy) · Hai bảng phần thưởng · Đại hội trí tuệ thiên hạ đệ nhất · Bản đồ 3D ngưỡng · Kiểm chứng ngược |
| 7 Từ ảo đến thật | `ch7_sim2real.html` | Bốn hạng · Mô phỏng PyGame · Sim-to-Real Pi Car X · Luồng dữ liệu |
| 8 Kết · phụ lục | `ch8_appendix.html` | Ứng dụng và lộ trình 8 tuần · Bốn đoạn mã phụ lục · Ngăn xếp kỹ thuật và khả năng tái lập |
| 9 Tự thử · vận động viên ảo 3D | `ch9_general.html` | Hướng dẫn thực hành: học cái gì · chuẩn bị · huấn luyện · video và bảng điều khiển · thử đổi phần thưởng (mã nguồn `code/ch9_humanoid/`, hình·video là màn hình dự kiến) |

## Thư mục

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **Lưu ý code/** Khóa API Google có trong notebook gốc đã được xóa khỏi bản tổng hợp. Để chạy, hãy đặt khóa của bạn vào biến môi trường `GOOGLE_API_KEY`.

## Nguyên tắc hiển thị số

Giá trị lấy từ bảng và hình của bài trình bày được ghi là "giá trị bài trình bày", còn giá trị thí nghiệm do trang này tạo ra được ghi riêng là "minh họa". Sự khác nhau giữa biểu đồ tóm tắt slide 12 (đánh dấu RandomForest thắng) và bảng đánh giá cuối (phần thưởng trung bình cao nhất Logistic 0.4) được ghi ở 6-3.

Giá trị lấy từ nhật ký chạy mã được ghi là "theo mã thực tế" · "chạy mã". Biểu đồ bài trình bày (CNN) và mã đã tải lên (MLP) khác mô hình nên được vẽ riêng ở 4-2; ngưỡng hạng của mô phỏng (chạy 0.40 · hạng 85%/60%) và các ví dụ phủ định được nêu ở 7-1·7-2.

## Bản quyền

Tên nhân vật, thiết lập và hình vẽ thuộc bản quyền của Ahn Sangsun, không được sử dụng khi chưa có sự cho phép.

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Не расслышал... Обучение с подкреплением и байесовский вывод для робота, который справляется с неполными текстовыми командами

> Лаборатория скромного робота · Разбор доклада на [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) (2026-02-28, дневная сессия 3, [расписание докладов](https://songys.github.io/2026Langcon/schedule.html))

Цикл из 9 глав (36 подразделов) с интерактивными объяснениями для неспециалистов о роботе, которого неполные команды (опечатки, размытые буквы, невнятная речь) не заставляют действовать наугад, а при низкой уверенности побуждают переспрашивать. Ведут Доктор, ассистент Хару, Исследователь-дрозофила и АбаБот, а также выступают стажёрки Сия и Моа и секретные члены команды X1–X3.

- Сайт: https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html
- Раздел: каталог www.ahnboat.xyz › **Articles & Presentations** › **Доклады на конференциях** › ИИ и роботы
- Репозиторий: https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- Смотрите также: [Атлас моделей машинного обучения](https://adminmrobo.github.io/machine_learning_model_atlas/) · [Атлас структур нейросетей](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (сравнение с обучением с подкреплением в 6-0)
- Первоисточник: Ahn Sangsun, «Применение моделирования на основе обучения с подкреплением для восполнения неполных команд», материалы доклада на Langcon 2026 (редакция от 2026-02-28)

Автор · Ан Сан Сун (www.ahnboat.xyz) · генеральный директор M-Robo

## Язык

Этот цикл доступен на корейском языке и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется переведённая версия. Если открыт адрес перевода, страница открывается как есть.
- Добавив к адресу `?lang=en`, можно сразу открыть нужный язык.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## Оглавление

| Глава | Файлы | подглава |
|---|---|---|
| Оглавление | `index.html` | Три строки · персонажи · общая картина · оглавление |
| 1 Почему скромный робот | `ch1_why.html` | Три риска · гибридная стратегия · структура Pi Car X · конвейер в три этапа |
| 2 Курс 01 Текстовый интеллект | `ch2_text.html` | Создание данных · семантическое расстояние и порог 0,40 · гибрид словарь + ИИ · иллюзия точности 99% (предательство) |
| 3 Курс 02 Визуальный интеллект | `ch3_image.html` | Буквы как картинки · набор шрифтов · отчёт модели классификации |
| 4 Курс 03 Интеллект камеры | `ch4_camera.html` | Слабое и сильное загрязнение · обучение на смеси и кривая падения · байесовская политика 90·70 |
| 5 Курс 04 Голосовой интеллект | `ch5_voice.html` | Волна и спектрограмма · наборы данных 1–3 · отчёт (48,0%) · слияние трёх чувств |
| 6 Учим скромности наградами | `ch6_rl.html` | Чем отличается обучение с подкреплением (сравнение с атласами машинного обучения и нейросетей) · основы обучения с подкреплением (бегущий робот) · две таблицы наград · турнир «Умнейший в мире» · 3D-карта порога · проверка «наоборот» |
| 7 От виртуального к реальному | `ch7_sim2real.html` | Четыре класса · симулятор PyGame · Sim-to-Real Pi Car X · поток данных |
| 8 Заключение · приложения | `ch8_appendix.html` | Применение и 8-недельная дорожная карта · четыре приложения с кодом · технологический стек и воспроизводимость |
| 9 Попробуйте сами · 3D-бегун-виртуал | `ch9_general.html` | Практическое руководство: что обучаем · подготовка · обучение · видео и панель · меняем награды (исходный код `code/ch9_humanoid/`, картинки и видео — ожидаемые экраны) |

## Папка

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **Примечание к code/** Ключ Google API, бывший в исходных ноутбуках, из очищенной версии удалён. Для запуска вставьте свой ключ в переменную окружения `GOOGLE_API_KEY`.

## Принцип обозначения чисел

Значения из таблиц и рисунков доклада отмечены как «значения из материалов доклада», а экспериментальные значения этой страницы — как «для пояснения». Различие между сводным графиком доклада (слайд 12, победитель RandomForest) и итоговой таблицей оценок (средняя награда, 1-е место Logistic 0,4) описано в 6-3.

Значения, взятые из журнала выполнения кода, помечены как «по коду» и «выполнение кода». График доклада (CNN) и загруженный код (MLP) — разные модели, поэтому в 4-2 они нарисованы отдельно. Границы классов симулятора (порог 0,40 · классы 85%/60%) и пример отрицательной формулировки — в 7-1 и 7-2.

## Авторское право

Авторские права на имена персонажей, их описания и изображения принадлежат Ан Сан Суну. Без разрешения их использовать нельзя.

---

<a id="en"></a>

# I didn't quite catch that... Reinforcement learning and Bayesian inference for robots that overcome incomplete text commands

> Humble Robot Lab · commentary on [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) (2026-02-28 afternoon session 3, [schedule](https://songys.github.io/2026Langcon/schedule.html))

A project in which a robot that receives imperfect commands (typos, blurry characters, mumbling) asks a question when its confidence is low instead of forcing its way ahead, presented as an interactive commentary of 9 chapters (36 minor chapters) for non-specialist readers. The Doctor, assistant Haru, the Fruit Fly Researcher, and AbaBot guide the reader, with Intern Sia, Moa, and the unreleased X1–X3 also appearing.

- Site: https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html
- Category: www.ahnboat.xyz catalog › **Articles & Presentations** › **Conference presentations** › AI·Robotics
- Repository: https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- See also: [Machine learning model atlas](https://adminmrobo.github.io/machine_learning_model_atlas/) · [Neural network atlas](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (compared with reinforcement learning in 6-0)
- Original source: Ahn Sangsun, "Applying reinforcement-learning modeling to complement incomplete commands", Langcon 2026 presentation materials (2026-02-28 edition)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc.

## Language

This series is available in the original Korean and in six foreign-language editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: when you first visit the Korean page, if your browser language is supported, you're moved to that language edition. If you enter through a translated address, it opens as is.
- Append `?lang=en` (or similar) to the address to open it directly in that language.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Chapter | Files | Number |
|---|---|---|
| Contents | `index.html` | Three-line summary · cast · big picture · contents |
| 1 Why a humble robot? | `ch1_why.html` | Three risks · hybrid strategy · Pi Car X structure · 3-stage pipeline |
| 2 Course 01 Text intelligence | `ch2_text.html` | Building data · semantic distance and the 0.40 threshold · dictionary + AI hybrid · the illusion of 99% accuracy (betrayal) |
| 3 Course 02 Image intelligence | `ch3_image.html` | Turning text into images · font dataset · classification model scorecard |
| 4 Course 03 Camera intelligence | `ch4_camera.html` | Weak and heavy contamination · mixed training and the drop curve · Bayesian 90·70 policy |
| 5 Course 04 Voice intelligence | `ch5_voice.html` | Waveforms and spectrograms · datasets 1–3 · scorecard (48.0%) · three-sense fusion |
| 6 Teaching humility with rewards | `ch6_rl.html` | How reinforcement learning is different (compared with the machine-learning and neural-network atlases) · RL basics (the running robot) · two reward tables · the World's No. 1 Intelligence Contest · 3D map of thresholds · reverse-thinking verification |
| 7 From virtual to physical | `ch7_sim2real.html` | Four grades · PyGame simulator · Pi Car X Sim-to-Real · data flow |
| 8 Closing · appendix | `ch8_appendix.html` | Applications and 8-week roadmap · four appendix code files · technology stack and reproducibility |
| 9 Try it yourself · 3D virtual runner | `ch9_general.html` | Practice guide: what to train · preparation · training · videos and dashboard · changing rewards (source code `code/ch9_humanoid/`; images and videos are expected screens) |

## Folders

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **code/ notice** The Google API key that was in the original notebooks has been removed from the cleaned-up version. To run it, set your own key in the environment variable `GOOGLE_API_KEY`.

## Principles for numbers

Values taken from the presentation's tables and figures are labeled "presentation value", and experimental values this page produced are labeled "illustrative" separately. The differences between the presentation's summary graph on slide 12 (RandomForest marked as winner) and the final evaluation table (average reward top: Logistic 0.4) are noted in 6-3.

Values taken from code execution logs are labeled "actual code basis" and "code run". The presentation's graph (CNN) and the uploaded code (MLP) use different models, so they are drawn separately in 4-2; the simulator's grade boundaries (run 0.40 · grade 85%/60%) and examples of negative-sentence execution are in 7-1 and 7-2.

## Copyright

The copyright in the character names, settings, and drawings belongs to Ahn Sangsun and may not be used without permission.

---

<a id="zh"></a>

# 没听清楚……克服不完整文字指令的机器人的强化学习与贝叶斯推断

> 谦逊的机器人实验室 · [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) 发表解说 (2026-02-28 下午场次3，[发表日程](https://songys.github.io/2026Langcon/schedule.html))

本项目将接收到不完整指令（错字 · 模糊的文字 · 含糊的发音）的机器人，设计为不硬行动作，而在把握不足时主动追问，并以面向非专业读者的交互式解说分为9章（36个中章节）呈现。由博士 · 助手小哈 · 果蝇研究员 · 算盘宝主持，实习生西娅 · 茉雅以及未公开的伙伴X1~X3也会登场。

- 网站：https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html
- 分类：www.ahnboat.xyz 目录 › **Articles & Presentations** › **学术会议发表** › AI·机器人
- 仓库：https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- 延伸阅读：[机器学习模型图鉴](https://adminmrobo.github.io/machine_learning_model_atlas/) · [神经网络结构图鉴](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)（在6-0中与强化学习比较）
- 原始资料：安相善，「用于弥补不完整指令的强化学习建模应用方案」，Langcon 2026发表资料（2026-02-28版）

撰稿 · 安相善 (www.ahnboat.xyz) · M-Robo 公司CEO

## 语言

本系列提供韩语原版及6种外语版本。

- 选择方法：在页面最上方菜单的🌐语言选择框或右下角的🌐横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，会切换到对应语言版。若以翻译版地址进入则直接打开。
- 在网址末尾加上`?lang=en`等即可直接以该语言打开。
- 语言版文件名格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## 目录

| 章 | 文件 | 中章节 |
|---|---|---|
| 目录 | `index.html` | 3行摘要 · 登场人物 · 全景图 · 目录 |
| 1 为什么要谦逊的机器人 | `ch1_why.html` | 三种风险 · 混合策略 · Pi Car X结构 · 3步流水线 |
| 2 过程01 文字智能 | `ch2_text.html` | 数据制作 · 语义距离与阈值0.40 · 词典 + AI混合 · 准确率99%的幻象（背叛） |
| 3 过程02 图像智能 | `ch3_image.html` | 把文字变成图像 · 字体数据集 · 分类模型成绩单 |
| 4 过程03 相机智能 | `ch4_camera.html` | 轻度·重度污染 · 混合学习与下降曲线 · 贝叶斯90·70策略 |
| 5 过程04 语音智能 | `ch5_voice.html` | 波形与频谱图 · 数据集1~3号 · 成绩单（48.0%）· 三种感官融合 |
| 6 用奖励教会谦逊 | `ch6_rl.html` | 强化学习有何不同（与机器学习·神经网络图鉴比较）· 强化学习基础（奔跑的机器人）· 两套奖励表 · 天下第一智能大赛 · 阈值3D地图 · 反向验证 |
| 7 从虚拟到实体 | `ch7_sim2real.html` | 四个等级 · PyGame仿真器 · Pi Car X Sim-to-Real · 数据流 |
| 8 结语 · 附录 | `ch8_appendix.html` | 用途与8周路线图 · 附录代码四个 · 技术栈与可复现性 |
| 9 亲自动手 · 3D虚拟跑者 | `ch9_general.html` | 实践指南：学习什么 · 准备 · 学习 · 视频与仪表盘 · 改变奖励（源代码`code/ch9_humanoid/`，图像·视频为预期画面） |

## 文件夹

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **code/ 注意** 原始笔记本中的Google API密钥已全部从整理版中删除。运行时请以环境变量`GOOGLE_API_KEY`填入您自己的密钥。

## 数字标示原则

从发表表格·图中取得的数值标为"发表资料数值"，本页制作的实验数值标为"说明用"。发表第12页摘要图（标示RandomForest获胜）与最终评估表（平均奖励第1名Logistic 0.4）不一致之处已在6-3中说明。

从代码运行记录取得的数值标为"实际代码基准"·"代码运行"。发表图（CNN）与上传代码（MLP）模型不同，因此在4-2中另行绘制；仿真器的等级边界（运行0.40 · 等级85%/60%）与否定句运行案例见7-1·7-2。

## 版权

角色名称、设定与图像的版权归安相善所有，未经许可不得使用。

---

<a id="ja"></a>

# Sorry, I didn't catch that... Reinforcement learning and Bayesian inference for a robot that overcomes incomplete text commands

> 謙虚なロボット研究室 · [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) 発表解説（2026-02-28 午後セッション3、[発表日程](https://songys.github.io/2026Langcon/schedule.html)）

不完全な命令（誤字・かすれた文字・つぶやき）を受けたロボットが、無理に動かず、確信が低ければ聞き返すよう作られたプロジェクトを、非専門の読者向けのインタラクティブ解説9章（中章36項目）で解きほぐしました。博士・助手のハル・ショウジョウバエ研究員・アバボットが進行し、インターンのシア・モアと未公開の仲間X1〜X3も登場します。

- サイト: https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html
- 分類: www.ahnboat.xyz カタログ › **Articles & Presentations** › **学術大会発表** › AI・ロボット
- リポジトリ: https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- あわせて見る: [機械学習モデル図鑑](https://adminmrobo.github.io/machine_learning_model_atlas/) · [ニューラルネットワーク構造図鑑](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)（6-0で強化学習と比較）
- 原資料: アン・サンソン、「不完全な命令を補うための強化学習モデリング適用案」、Langcon 2026 発表資料（2026-02-28版）

執筆 · アン・サンソン（www.ahnboat.xyz）· (株)M-Robo 代表

## 言語

このシリーズは韓国語の原本と外国語版6言語で見ることができます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ったとき、ブラウザの言語が対応言語であればその言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語でそのまま開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## 目次

| 章 | ファイル | 中チャプター |
|---|---|---|
| 目次 | `index.html` | 3行要約 · 登場人物 · 全体像 · 目次 |
| 1 なぜ謙虚なロボットか | `ch1_why.html` | 三つの危険 · ハイブリッド戦略 · Pi Car Xの構造 · 3段階パイプライン |
| 2 過程01 テキスト知能 | `ch2_text.html` | データ作り · 意味距離としきい値0.40 · 辞書 + AIのハイブリッド · 正解率99%の幻（裏切り） |
| 3 過程02 画像知能 | `ch3_image.html` | 文字を絵に · フォントのデータセット · 分類モデルの成績表 |
| 4 過程03 カメラ知能 | `ch4_camera.html` | 弱い・強い汚れ · 混合学習と低下曲線 · ベイズ90・70ポリシー |
| 5 過程04 音声知能 | `ch5_voice.html` | 波形とスペクトログラム · データセット1〜3番 · 成績表（48.0%） · 三感覚の融合 |
| 6 報酬で謙虚さを教える | `ch6_rl.html` | 強化学習は何が違うのか（機械学習・ニューラルネットワーク図鑑と比較） · 強化学習の基本（走るロボット） · 報酬表2種類 · 天下一知能大会 · しきい値の3D地図 · 逆発想の検証 |
| 7 仮想から実機へ | `ch7_sim2real.html` | 4つの等級 · PyGameシミュレーター · Pi Car X Sim-to-Real · データの流れ |
| 8 締めくくり · 付録 | `ch8_appendix.html` | 使い道と8週間のロードマップ · 付録のコード4つ · 技術スタックと再現性 |
| 9 自分で試す · 3D仮想走者 | `ch9_general.html` | 実習ガイド: 何を学習させるか · 準備 · 学習 · 映像とダッシュボード · 報酬を変えてみる（ソースコード `code/ch9_humanoid/`、図・映像は予想画面） |

## フォルダ

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **code/ のお知らせ** 元のノートブックにあったGoogle APIキーは、整理版からすべて削除しました。実行するには自分のキーを環境変数 `GOOGLE_API_KEY` に入れてください。

## 数字表示の原則

発表の表・図から写した値は「発表資料の値」、このページが作った実験の値は「説明用」として別に表示しました。発表12ページの要約グラフ（RandomForestが優勝表示）と最終評価の表（平均報酬1位のLogistic 0.4）が違う点は6-3に書いています。

コード実行の記録から写した値は「実際のコード基準」「コード実行」として表示しました。発表のグラフ（CNN）とアップロードされたコード（MLP）はモデルが違うため4-2に別に描き、シミュレーターの等級の境界（実行0.40・等級85%/60%）と否定文の実行例は7-1・7-2にあります。

## 著作権

キャラクター名・設定・絵の著作権はアン・サンソンにあり、許可なく使用することはできません。

---

<a id="uz"></a>

# Eshitmadim... Toʻliq boʻlmagan matn buyrugʻini yengadigan robotning mustahkamlovchi oʻrganishi va Bayes xulosasi

> Kamtarin robot laboratoriyasi · [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) taqdimot sharhi (2026-02-28 tushdan keyingi 3-sessiya, [taqdimot jadvali](https://songys.github.io/2026Langcon/schedule.html))

To'liq bo'lmagan buyruq (imloviy xato · xira belgi · pichirlash) olgan robot zoʻrlab harakat qilmasligini, ishonchi past boʻlsa soʻrashini koʻrsatuvchi loyiha noutexnik oʻquvchi uchun interaktiv sharhda 9 bob (36 ta kichik bob)da tushuntirilgan. Doktor · yordamchi Haru · Meva pashshasi tadqiqotchisi · AbaBot yetakchilik qiladi; yordamchi Sia · Moa va nashr etilmagan oila a'zolari X1~X3 ham ishtirok etadi.

- Sayt: https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html
- Toifa: www.ahnboat.xyz katalogi › **Articles & Presentations** › **Ilmiy konferensiya taqdimotlari** › AI·robot
- Ombor: https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- Shuningdek koʻring: [Mashinaviy oʻqitish modellari katalogi](https://adminmrobo.github.io/machine_learning_model_atlas/) · [Neyron tarmoq tuzilmalari katalogi](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (6-0 da mustahkamlovchi oʻrganish bilan solishtirilgan)
- Asl maʼlumot: Ahn Sangsun, «Toʻliq boʻlmagan buyruqni toʻldirish uchun mustahkamlovchi oʻrganish modelini qoʻllash», Langcon 2026 taqdimot materiali (2026-02-28 nashri)

Muallif · Ahn Sangsun (www.ahnboat.xyz) · (M-Robo kompaniyasi) rahbari

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet tilidagi variantda koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovchi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda, brauzer tili qoʻllanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda toʻgʻridan ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija

| bob | Fayllar | o‘rta bob |
|---|---|---|
| Mundarija | `index.html` | 3 qatorli xulosa · qahramonlar · katta manzara · mundarija |
| 1 Nega kamtarin robot kerak | `ch1_why.html` | Uch xavf · gibrid strategiya · Pi Car X tuzilmasi · 3 bosqichli quvur |
| 2 Bosqich 01 Matn intellekti | `ch2_text.html` | Maʼlumot yaratish · maʼno masofasi va 0.40 chegarasi · lugʻat + AI gibridi · 99% aniqlikning xayoli (xiyonat) |
| 3 Bosqich 02 Tasvir intellekti | `ch3_image.html` | Harfni rasmga aylantirish · shrift maʼlumotlar toʻplami · tasniflash modeli natijalari |
| 4 Bosqich 03 Kamera intellekti | `ch4_camera.html` | Kuchsiz va kuchli ifloslanish · aralash oʻrganish va pasayish egri chizigʻi · Bayes 90·70 siyosati |
| 5 Bosqich 04 Ovoz intellekti | `ch5_voice.html` | Toʻlqin va spektrogramma · maʼlumot toʻplami 1~3 · natija (48.0%) · uch sezgi birlashmasi |
| 6 Kamtarlikni mukofot bilan oʻrgatish | `ch6_rl.html` | Mustahkamlovchi oʻrganish nimasi bilan farq qiladi (mashinaviy oʻqitish va neyron tarmoq katalogi bilan solishtirish) · asoslari (yuguruvchi robot) · ikki mukofot jadvali · Hammadan aqlli tanlov · chegara 3D xaritasi · teskari tekshiruv |
| 7 Virtualdan realga | `ch7_sim2real.html` | Toʻrt daraja · PyGame simulyatori · Pi Car X Sim-to-Real · maʼlumot oqimi |
| 8 Xulosa · ilova | `ch8_appendix.html` | Qoʻllanish va 8 haftalik yoʻl xaritasi · toʻrtta ilova kodi · texnologik stek va takrorlanuvchanlik |
| 9 Oʻzingiz sinab koʻring · 3D virtual yuguruvchi | `ch9_general.html` | Amaliy qoʻllanma: nimani oʻqitamiz · tayyorgarlik · oʻqitish · video va panel · mukofotni oʻzgartirish (manba kod `code/ch9_humanoid/`, rasm va videolar kutilayotgan ekran) |

## Papka

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **code/ eslatmasi** Asl daftarda boʻlgan Google API kaliti toza nusxadan olib tashlangan. Ishga tushirish uchun oʻz kalitingizni `GOOGLE_API_KEY` muhit oʻzgaruvchisiga qoʻying.

## Raqamlarni belgilash tamoyili

Taqdimot jadvallari va rasmlaridan olingan qiymatlar "taqdimot materialidagi qiymat", bu sahifa tajribalari "tushuntirish uchun" deb alohida belgilangan. Taqdimot 12-sahifasidagi xulosa grafigi (RandomForest gʻolib belgisi) va yakuniy baholash jadvali (oʻrtacha mukofot boʻyicha 1-oʻrin Logistic 0.4) bir-biridan farq qilishi 6-3 da yozilgan.

Kod ishga tushirish yozuvlaridan olingan qiymatlar "haqiqiy kod asosida" va "kod ijrosi" deb belgilangan. Taqdimot grafigi (CNN) va yuklangan kod (MLP) modeli boshqa boʻlgani uchun 4-2 da alohida chizilgan; simulyatorning daraja chegaralari (ijro 0.40 · daraja 85%/60%) va inkor gapli ijro misollari 7-1·7-2 da.

## Mualliflik huquqi

Qahramonlar nomi, sozlamalari va rasmlarining mualliflik huquqi Ahn Sangsunga tegishli va ruxsatsiz ishlatilishi mumkin emas.

---

<a id="ru"></a>

# Не расслышал... Обучение с подкреплением и байесовский вывод для робота, который справляется с неполными текстовыми командами

> Лаборатория скромного робота · Разбор доклада на [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) (2026-02-28, дневная сессия 3, [расписание докладов](https://songys.github.io/2026Langcon/schedule.html))

Цикл из 9 глав (36 подразделов) с интерактивными объяснениями для неспециалистов о роботе, которого неполные команды (опечатки, размытые буквы, невнятная речь) не заставляют действовать наугад, а при низкой уверенности побуждают переспрашивать. Ведут Доктор, ассистент Хару, Исследователь-дрозофила и АбаБот, а также выступают стажёрки Сия и Моа и секретные члены команды X1–X3.

- Сайт: https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html
- Раздел: каталог www.ahnboat.xyz › **Articles & Presentations** › **Доклады на конференциях** › ИИ и роботы
- Репозиторий: https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- Смотрите также: [Атлас моделей машинного обучения](https://adminmrobo.github.io/machine_learning_model_atlas/) · [Атлас структур нейросетей](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (сравнение с обучением с подкреплением в 6-0)
- Первоисточник: Ahn Sangsun, «Применение моделирования на основе обучения с подкреплением для восполнения неполных команд», материалы доклада на Langcon 2026 (редакция от 2026-02-28)

Автор · Ан Сан Сун (www.ahnboat.xyz) · генеральный директор M-Robo

## Язык

Этот цикл доступен на корейском языке и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется переведённая версия. Если открыт адрес перевода, страница открывается как есть.
- Добавив к адресу `?lang=en`, можно сразу открыть нужный язык.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## Оглавление

| Глава | Файлы | подглава |
|---|---|---|
| Оглавление | `index.html` | Три строки · персонажи · общая картина · оглавление |
| 1 Почему скромный робот | `ch1_why.html` | Три риска · гибридная стратегия · структура Pi Car X · конвейер в три этапа |
| 2 Курс 01 Текстовый интеллект | `ch2_text.html` | Создание данных · семантическое расстояние и порог 0,40 · гибрид словарь + ИИ · иллюзия точности 99% (предательство) |
| 3 Курс 02 Визуальный интеллект | `ch3_image.html` | Буквы как картинки · набор шрифтов · отчёт модели классификации |
| 4 Курс 03 Интеллект камеры | `ch4_camera.html` | Слабое и сильное загрязнение · обучение на смеси и кривая падения · байесовская политика 90·70 |
| 5 Курс 04 Голосовой интеллект | `ch5_voice.html` | Волна и спектрограмма · наборы данных 1–3 · отчёт (48,0%) · слияние трёх чувств |
| 6 Учим скромности наградами | `ch6_rl.html` | Чем отличается обучение с подкреплением (сравнение с атласами машинного обучения и нейросетей) · основы обучения с подкреплением (бегущий робот) · две таблицы наград · турнир «Умнейший в мире» · 3D-карта порога · проверка «наоборот» |
| 7 От виртуального к реальному | `ch7_sim2real.html` | Четыре класса · симулятор PyGame · Sim-to-Real Pi Car X · поток данных |
| 8 Заключение · приложения | `ch8_appendix.html` | Применение и 8-недельная дорожная карта · четыре приложения с кодом · технологический стек и воспроизводимость |
| 9 Попробуйте сами · 3D-бегун-виртуал | `ch9_general.html` | Практическое руководство: что обучаем · подготовка · обучение · видео и панель · меняем награды (исходный код `code/ch9_humanoid/`, картинки и видео — ожидаемые экраны) |

## Папка

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **Примечание к code/** Ключ Google API, бывший в исходных ноутбуках, из очищенной версии удалён. Для запуска вставьте свой ключ в переменную окружения `GOOGLE_API_KEY`.

## Принцип обозначения чисел

Значения из таблиц и рисунков доклада отмечены как «значения из материалов доклада», а экспериментальные значения этой страницы — как «для пояснения». Различие между сводным графиком доклада (слайд 12, победитель RandomForest) и итоговой таблицей оценок (средняя награда, 1-е место Logistic 0,4) описано в 6-3.

Значения, взятые из журнала выполнения кода, помечены как «по коду» и «выполнение кода». График доклада (CNN) и загруженный код (MLP) — разные модели, поэтому в 4-2 они нарисованы отдельно. Границы классов симулятора (порог 0,40 · классы 85%/60%) и пример отрицательной формулировки — в 7-1 и 7-2.

## Авторское право

Авторские права на имена персонажей, их описания и изображения принадлежат Ан Сан Суну. Без разрешения их использовать нельзя.

---

<a id="vi"></a>

# Xin lỗi, tôi nghe chưa rõ... Học tăng cường và suy luận Bayes của robot vượt qua lệnh văn bản không hoàn chỉnh

> Phòng thí nghiệm robot khiêm tốn · Giải thích bài trình bày [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) (2026-02-28 phiên chiều 3, [Lịch trình](https://songys.github.io/2026Langcon/schedule.html))

Dự án làm cho robot nhận lệnh không hoàn chỉnh (lỗi chính tả · chữ mờ · lí nhí) không cố di chuyển miễn cưỡng mà hỏi lại khi độ tin cậy thấp, được trình bày qua 9 chương giải thích tương tác (36 mục) dành cho người không chuyên. Tiến sĩ · trợ lý Haru · nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt, cùng thực tập sinh Sia · Moa và các nhân vật X1~X3 chưa công bố.

- Trang: https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html
- Phân loại: danh mục www.ahnboat.xyz › **Articles & Presentations** › **Bài trình bày hội nghị** › AI·Robot
- Kho mã: https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- Xem thêm: [Sách tra mô hình học máy](https://adminmrobo.github.io/machine_learning_model_atlas/) · [Sách tra cấu trúc mạng nơ-ron](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (so sánh học tăng cường ở 6-0)
- Tài liệu gốc: Ahn Sangsun, 「Ứng dụng mô hình hóa học tăng cường để bổ sung lệnh không hoàn chỉnh」, tài liệu trình bày Langcon 2026 (bản 2026-02-28)

Biên soạn · Ahn Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo

## Ngôn ngữ

Chương trình này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là một ngôn ngữ được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## Mục lục

| Chương | Tệp | Mục nhỏ |
|---|---|---|
| Mục lục | `index.html` | Tóm tắt 3 dòng · Nhân vật · Bức tranh tổng thể · Mục lục |
| 1 Vì sao robot phải khiêm tốn | `ch1_why.html` | Ba rủi ro · Chiến lược lai · Cấu trúc Pi Car X · Pipeline 3 bước |
| 2 Khóa 01 Trí tuệ văn bản | `ch2_text.html` | Tạo dữ liệu · Khoảng cách ngữ nghĩa và ngưỡng 0.40 · Lai từ điển + AI · Ảo tưởng độ chính xác 99% (phản bội) |
| 3 Khóa 02 Trí tuệ hình ảnh | `ch3_image.html` | Biến chữ thành hình · Bộ dữ liệu font · Bảng điểm mô hình phân loại |
| 4 Khóa 03 Trí tuệ camera | `ch4_camera.html` | Nhiễm bẩn nhẹ·nặng · Học trộn và đường suy giảm · Chính sách Bayes 90·70 |
| 5 Khóa 04 Trí tuệ âm thanh | `ch5_voice.html` | Sóng âm và phổ · Bộ dữ liệu 1~3 · Bảng điểm (48.0%) · Gộp ba cảm biến |
| 6 Dạy sự khiêm tốn bằng phần thưởng | `ch6_rl.html` | Học tăng cường khác gì (so sánh với sách tra học máy·mạng nơ-ron) · Cơ bản học tăng cường (robot chạy) · Hai bảng phần thưởng · Đại hội trí tuệ thiên hạ đệ nhất · Bản đồ 3D ngưỡng · Kiểm chứng ngược |
| 7 Từ ảo đến thật | `ch7_sim2real.html` | Bốn hạng · Mô phỏng PyGame · Sim-to-Real Pi Car X · Luồng dữ liệu |
| 8 Kết · phụ lục | `ch8_appendix.html` | Ứng dụng và lộ trình 8 tuần · Bốn đoạn mã phụ lục · Ngăn xếp kỹ thuật và khả năng tái lập |
| 9 Tự thử · vận động viên ảo 3D | `ch9_general.html` | Hướng dẫn thực hành: học cái gì · chuẩn bị · huấn luyện · video và bảng điều khiển · thử đổi phần thưởng (mã nguồn `code/ch9_humanoid/`, hình·video là màn hình dự kiến) |

## Thư mục

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **Lưu ý code/** Khóa API Google có trong notebook gốc đã được xóa khỏi bản tổng hợp. Để chạy, hãy đặt khóa của bạn vào biến môi trường `GOOGLE_API_KEY`.

## Nguyên tắc hiển thị số

Giá trị lấy từ bảng và hình của bài trình bày được ghi là "giá trị bài trình bày", còn giá trị thí nghiệm do trang này tạo ra được ghi riêng là "minh họa". Sự khác nhau giữa biểu đồ tóm tắt slide 12 (đánh dấu RandomForest thắng) và bảng đánh giá cuối (phần thưởng trung bình cao nhất Logistic 0.4) được ghi ở 6-3.

Giá trị lấy từ nhật ký chạy mã được ghi là "theo mã thực tế" · "chạy mã". Biểu đồ bài trình bày (CNN) và mã đã tải lên (MLP) khác mô hình nên được vẽ riêng ở 4-2; ngưỡng hạng của mô phỏng (chạy 0.40 · hạng 85%/60%) và các ví dụ phủ định được nêu ở 7-1·7-2.

## Bản quyền

Tên nhân vật, thiết lập và hình vẽ thuộc bản quyền của Ahn Sangsun, không được sử dụng khi chưa có sự cho phép.

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Xin lỗi, tôi nghe chưa rõ... Học tăng cường và suy luận Bayes của robot vượt qua lệnh văn bản không hoàn chỉnh

> Phòng thí nghiệm robot khiêm tốn · Giải thích bài trình bày [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) (2026-02-28 phiên chiều 3, [Lịch trình](https://songys.github.io/2026Langcon/schedule.html))

Dự án làm cho robot nhận lệnh không hoàn chỉnh (lỗi chính tả · chữ mờ · lí nhí) không cố di chuyển miễn cưỡng mà hỏi lại khi độ tin cậy thấp, được trình bày qua 9 chương giải thích tương tác (36 mục) dành cho người không chuyên. Tiến sĩ · trợ lý Haru · nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt, cùng thực tập sinh Sia · Moa và các nhân vật X1~X3 chưa công bố.

- Trang: https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html
- Phân loại: danh mục www.ahnboat.xyz › **Articles & Presentations** › **Bài trình bày hội nghị** › AI·Robot
- Kho mã: https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- Xem thêm: [Sách tra mô hình học máy](https://adminmrobo.github.io/machine_learning_model_atlas/) · [Sách tra cấu trúc mạng nơ-ron](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (so sánh học tăng cường ở 6-0)
- Tài liệu gốc: Ahn Sangsun, 「Ứng dụng mô hình hóa học tăng cường để bổ sung lệnh không hoàn chỉnh」, tài liệu trình bày Langcon 2026 (bản 2026-02-28)

Biên soạn · Ahn Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo

## Ngôn ngữ

Chương trình này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là một ngôn ngữ được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## Mục lục

| Chương | Tệp | Mục nhỏ |
|---|---|---|
| Mục lục | `index.html` | Tóm tắt 3 dòng · Nhân vật · Bức tranh tổng thể · Mục lục |
| 1 Vì sao robot phải khiêm tốn | `ch1_why.html` | Ba rủi ro · Chiến lược lai · Cấu trúc Pi Car X · Pipeline 3 bước |
| 2 Khóa 01 Trí tuệ văn bản | `ch2_text.html` | Tạo dữ liệu · Khoảng cách ngữ nghĩa và ngưỡng 0.40 · Lai từ điển + AI · Ảo tưởng độ chính xác 99% (phản bội) |
| 3 Khóa 02 Trí tuệ hình ảnh | `ch3_image.html` | Biến chữ thành hình · Bộ dữ liệu font · Bảng điểm mô hình phân loại |
| 4 Khóa 03 Trí tuệ camera | `ch4_camera.html` | Nhiễm bẩn nhẹ·nặng · Học trộn và đường suy giảm · Chính sách Bayes 90·70 |
| 5 Khóa 04 Trí tuệ âm thanh | `ch5_voice.html` | Sóng âm và phổ · Bộ dữ liệu 1~3 · Bảng điểm (48.0%) · Gộp ba cảm biến |
| 6 Dạy sự khiêm tốn bằng phần thưởng | `ch6_rl.html` | Học tăng cường khác gì (so sánh với sách tra học máy·mạng nơ-ron) · Cơ bản học tăng cường (robot chạy) · Hai bảng phần thưởng · Đại hội trí tuệ thiên hạ đệ nhất · Bản đồ 3D ngưỡng · Kiểm chứng ngược |
| 7 Từ ảo đến thật | `ch7_sim2real.html` | Bốn hạng · Mô phỏng PyGame · Sim-to-Real Pi Car X · Luồng dữ liệu |
| 8 Kết · phụ lục | `ch8_appendix.html` | Ứng dụng và lộ trình 8 tuần · Bốn đoạn mã phụ lục · Ngăn xếp kỹ thuật và khả năng tái lập |
| 9 Tự thử · vận động viên ảo 3D | `ch9_general.html` | Hướng dẫn thực hành: học cái gì · chuẩn bị · huấn luyện · video và bảng điều khiển · thử đổi phần thưởng (mã nguồn `code/ch9_humanoid/`, hình·video là màn hình dự kiến) |

## Thư mục

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **Lưu ý code/** Khóa API Google có trong notebook gốc đã được xóa khỏi bản tổng hợp. Để chạy, hãy đặt khóa của bạn vào biến môi trường `GOOGLE_API_KEY`.

## Nguyên tắc hiển thị số

Giá trị lấy từ bảng và hình của bài trình bày được ghi là "giá trị bài trình bày", còn giá trị thí nghiệm do trang này tạo ra được ghi riêng là "minh họa". Sự khác nhau giữa biểu đồ tóm tắt slide 12 (đánh dấu RandomForest thắng) và bảng đánh giá cuối (phần thưởng trung bình cao nhất Logistic 0.4) được ghi ở 6-3.

Giá trị lấy từ nhật ký chạy mã được ghi là "theo mã thực tế" · "chạy mã". Biểu đồ bài trình bày (CNN) và mã đã tải lên (MLP) khác mô hình nên được vẽ riêng ở 4-2; ngưỡng hạng của mô phỏng (chạy 0.40 · hạng 85%/60%) và các ví dụ phủ định được nêu ở 7-1·7-2.

## Bản quyền

Tên nhân vật, thiết lập và hình vẽ thuộc bản quyền của Ahn Sangsun, không được sử dụng khi chưa có sự cho phép.

---

<a id="en"></a>

# I didn't quite catch that... Reinforcement learning and Bayesian inference for robots that overcome incomplete text commands

> Humble Robot Lab · commentary on [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) (2026-02-28 afternoon session 3, [schedule](https://songys.github.io/2026Langcon/schedule.html))

A project in which a robot that receives imperfect commands (typos, blurry characters, mumbling) asks a question when its confidence is low instead of forcing its way ahead, presented as an interactive commentary of 9 chapters (36 minor chapters) for non-specialist readers. The Doctor, assistant Haru, the Fruit Fly Researcher, and AbaBot guide the reader, with Intern Sia, Moa, and the unreleased X1–X3 also appearing.

- Site: https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html
- Category: www.ahnboat.xyz catalog › **Articles & Presentations** › **Conference presentations** › AI·Robotics
- Repository: https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- See also: [Machine learning model atlas](https://adminmrobo.github.io/machine_learning_model_atlas/) · [Neural network atlas](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (compared with reinforcement learning in 6-0)
- Original source: Ahn Sangsun, "Applying reinforcement-learning modeling to complement incomplete commands", Langcon 2026 presentation materials (2026-02-28 edition)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc.

## Language

This series is available in the original Korean and in six foreign-language editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: when you first visit the Korean page, if your browser language is supported, you're moved to that language edition. If you enter through a translated address, it opens as is.
- Append `?lang=en` (or similar) to the address to open it directly in that language.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Chapter | Files | Number |
|---|---|---|
| Contents | `index.html` | Three-line summary · cast · big picture · contents |
| 1 Why a humble robot? | `ch1_why.html` | Three risks · hybrid strategy · Pi Car X structure · 3-stage pipeline |
| 2 Course 01 Text intelligence | `ch2_text.html` | Building data · semantic distance and the 0.40 threshold · dictionary + AI hybrid · the illusion of 99% accuracy (betrayal) |
| 3 Course 02 Image intelligence | `ch3_image.html` | Turning text into images · font dataset · classification model scorecard |
| 4 Course 03 Camera intelligence | `ch4_camera.html` | Weak and heavy contamination · mixed training and the drop curve · Bayesian 90·70 policy |
| 5 Course 04 Voice intelligence | `ch5_voice.html` | Waveforms and spectrograms · datasets 1–3 · scorecard (48.0%) · three-sense fusion |
| 6 Teaching humility with rewards | `ch6_rl.html` | How reinforcement learning is different (compared with the machine-learning and neural-network atlases) · RL basics (the running robot) · two reward tables · the World's No. 1 Intelligence Contest · 3D map of thresholds · reverse-thinking verification |
| 7 From virtual to physical | `ch7_sim2real.html` | Four grades · PyGame simulator · Pi Car X Sim-to-Real · data flow |
| 8 Closing · appendix | `ch8_appendix.html` | Applications and 8-week roadmap · four appendix code files · technology stack and reproducibility |
| 9 Try it yourself · 3D virtual runner | `ch9_general.html` | Practice guide: what to train · preparation · training · videos and dashboard · changing rewards (source code `code/ch9_humanoid/`; images and videos are expected screens) |

## Folders

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **code/ notice** The Google API key that was in the original notebooks has been removed from the cleaned-up version. To run it, set your own key in the environment variable `GOOGLE_API_KEY`.

## Principles for numbers

Values taken from the presentation's tables and figures are labeled "presentation value", and experimental values this page produced are labeled "illustrative" separately. The differences between the presentation's summary graph on slide 12 (RandomForest marked as winner) and the final evaluation table (average reward top: Logistic 0.4) are noted in 6-3.

Values taken from code execution logs are labeled "actual code basis" and "code run". The presentation's graph (CNN) and the uploaded code (MLP) use different models, so they are drawn separately in 4-2; the simulator's grade boundaries (run 0.40 · grade 85%/60%) and examples of negative-sentence execution are in 7-1 and 7-2.

## Copyright

The copyright in the character names, settings, and drawings belongs to Ahn Sangsun and may not be used without permission.

---

<a id="zh"></a>

# 没听清楚……克服不完整文字指令的机器人的强化学习与贝叶斯推断

> 谦逊的机器人实验室 · [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) 发表解说 (2026-02-28 下午场次3，[发表日程](https://songys.github.io/2026Langcon/schedule.html))

本项目将接收到不完整指令（错字 · 模糊的文字 · 含糊的发音）的机器人，设计为不硬行动作，而在把握不足时主动追问，并以面向非专业读者的交互式解说分为9章（36个中章节）呈现。由博士 · 助手小哈 · 果蝇研究员 · 算盘宝主持，实习生西娅 · 茉雅以及未公开的伙伴X1~X3也会登场。

- 网站：https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html
- 分类：www.ahnboat.xyz 目录 › **Articles & Presentations** › **学术会议发表** › AI·机器人
- 仓库：https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- 延伸阅读：[机器学习模型图鉴](https://adminmrobo.github.io/machine_learning_model_atlas/) · [神经网络结构图鉴](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)（在6-0中与强化学习比较）
- 原始资料：安相善，「用于弥补不完整指令的强化学习建模应用方案」，Langcon 2026发表资料（2026-02-28版）

撰稿 · 安相善 (www.ahnboat.xyz) · M-Robo 公司CEO

## 语言

本系列提供韩语原版及6种外语版本。

- 选择方法：在页面最上方菜单的🌐语言选择框或右下角的🌐横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为支持的语言，会切换到对应语言版。若以翻译版地址进入则直接打开。
- 在网址末尾加上`?lang=en`等即可直接以该语言打开。
- 语言版文件名格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## 目录

| 章 | 文件 | 中章节 |
|---|---|---|
| 目录 | `index.html` | 3行摘要 · 登场人物 · 全景图 · 目录 |
| 1 为什么要谦逊的机器人 | `ch1_why.html` | 三种风险 · 混合策略 · Pi Car X结构 · 3步流水线 |
| 2 过程01 文字智能 | `ch2_text.html` | 数据制作 · 语义距离与阈值0.40 · 词典 + AI混合 · 准确率99%的幻象（背叛） |
| 3 过程02 图像智能 | `ch3_image.html` | 把文字变成图像 · 字体数据集 · 分类模型成绩单 |
| 4 过程03 相机智能 | `ch4_camera.html` | 轻度·重度污染 · 混合学习与下降曲线 · 贝叶斯90·70策略 |
| 5 过程04 语音智能 | `ch5_voice.html` | 波形与频谱图 · 数据集1~3号 · 成绩单（48.0%）· 三种感官融合 |
| 6 用奖励教会谦逊 | `ch6_rl.html` | 强化学习有何不同（与机器学习·神经网络图鉴比较）· 强化学习基础（奔跑的机器人）· 两套奖励表 · 天下第一智能大赛 · 阈值3D地图 · 反向验证 |
| 7 从虚拟到实体 | `ch7_sim2real.html` | 四个等级 · PyGame仿真器 · Pi Car X Sim-to-Real · 数据流 |
| 8 结语 · 附录 | `ch8_appendix.html` | 用途与8周路线图 · 附录代码四个 · 技术栈与可复现性 |
| 9 亲自动手 · 3D虚拟跑者 | `ch9_general.html` | 实践指南：学习什么 · 准备 · 学习 · 视频与仪表盘 · 改变奖励（源代码`code/ch9_humanoid/`，图像·视频为预期画面） |

## 文件夹

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **code/ 注意** 原始笔记本中的Google API密钥已全部从整理版中删除。运行时请以环境变量`GOOGLE_API_KEY`填入您自己的密钥。

## 数字标示原则

从发表表格·图中取得的数值标为"发表资料数值"，本页制作的实验数值标为"说明用"。发表第12页摘要图（标示RandomForest获胜）与最终评估表（平均奖励第1名Logistic 0.4）不一致之处已在6-3中说明。

从代码运行记录取得的数值标为"实际代码基准"·"代码运行"。发表图（CNN）与上传代码（MLP）模型不同，因此在4-2中另行绘制；仿真器的等级边界（运行0.40 · 等级85%/60%）与否定句运行案例见7-1·7-2。

## 版权

角色名称、设定与图像的版权归安相善所有，未经许可不得使用。

---

<a id="ja"></a>

# Sorry, I didn't catch that... Reinforcement learning and Bayesian inference for a robot that overcomes incomplete text commands

> 謙虚なロボット研究室 · [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) 発表解説（2026-02-28 午後セッション3、[発表日程](https://songys.github.io/2026Langcon/schedule.html)）

不完全な命令（誤字・かすれた文字・つぶやき）を受けたロボットが、無理に動かず、確信が低ければ聞き返すよう作られたプロジェクトを、非専門の読者向けのインタラクティブ解説9章（中章36項目）で解きほぐしました。博士・助手のハル・ショウジョウバエ研究員・アバボットが進行し、インターンのシア・モアと未公開の仲間X1〜X3も登場します。

- サイト: https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html
- 分類: www.ahnboat.xyz カタログ › **Articles & Presentations** › **学術大会発表** › AI・ロボット
- リポジトリ: https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- あわせて見る: [機械学習モデル図鑑](https://adminmrobo.github.io/machine_learning_model_atlas/) · [ニューラルネットワーク構造図鑑](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)（6-0で強化学習と比較）
- 原資料: アン・サンソン、「不完全な命令を補うための強化学習モデリング適用案」、Langcon 2026 発表資料（2026-02-28版）

執筆 · アン・サンソン（www.ahnboat.xyz）· (株)M-Robo 代表

## 言語

このシリーズは韓国語の原本と外国語版6言語で見ることができます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ったとき、ブラウザの言語が対応言語であればその言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語でそのまま開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## 目次

| 章 | ファイル | 中チャプター |
|---|---|---|
| 目次 | `index.html` | 3行要約 · 登場人物 · 全体像 · 目次 |
| 1 なぜ謙虚なロボットか | `ch1_why.html` | 三つの危険 · ハイブリッド戦略 · Pi Car Xの構造 · 3段階パイプライン |
| 2 過程01 テキスト知能 | `ch2_text.html` | データ作り · 意味距離としきい値0.40 · 辞書 + AIのハイブリッド · 正解率99%の幻（裏切り） |
| 3 過程02 画像知能 | `ch3_image.html` | 文字を絵に · フォントのデータセット · 分類モデルの成績表 |
| 4 過程03 カメラ知能 | `ch4_camera.html` | 弱い・強い汚れ · 混合学習と低下曲線 · ベイズ90・70ポリシー |
| 5 過程04 音声知能 | `ch5_voice.html` | 波形とスペクトログラム · データセット1〜3番 · 成績表（48.0%） · 三感覚の融合 |
| 6 報酬で謙虚さを教える | `ch6_rl.html` | 強化学習は何が違うのか（機械学習・ニューラルネットワーク図鑑と比較） · 強化学習の基本（走るロボット） · 報酬表2種類 · 天下一知能大会 · しきい値の3D地図 · 逆発想の検証 |
| 7 仮想から実機へ | `ch7_sim2real.html` | 4つの等級 · PyGameシミュレーター · Pi Car X Sim-to-Real · データの流れ |
| 8 締めくくり · 付録 | `ch8_appendix.html` | 使い道と8週間のロードマップ · 付録のコード4つ · 技術スタックと再現性 |
| 9 自分で試す · 3D仮想走者 | `ch9_general.html` | 実習ガイド: 何を学習させるか · 準備 · 学習 · 映像とダッシュボード · 報酬を変えてみる（ソースコード `code/ch9_humanoid/`、図・映像は予想画面） |

## フォルダ

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **code/ のお知らせ** 元のノートブックにあったGoogle APIキーは、整理版からすべて削除しました。実行するには自分のキーを環境変数 `GOOGLE_API_KEY` に入れてください。

## 数字表示の原則

発表の表・図から写した値は「発表資料の値」、このページが作った実験の値は「説明用」として別に表示しました。発表12ページの要約グラフ（RandomForestが優勝表示）と最終評価の表（平均報酬1位のLogistic 0.4）が違う点は6-3に書いています。

コード実行の記録から写した値は「実際のコード基準」「コード実行」として表示しました。発表のグラフ（CNN）とアップロードされたコード（MLP）はモデルが違うため4-2に別に描き、シミュレーターの等級の境界（実行0.40・等級85%/60%）と否定文の実行例は7-1・7-2にあります。

## 著作権

キャラクター名・設定・絵の著作権はアン・サンソンにあり、許可なく使用することはできません。

---

<a id="uz"></a>

# Eshitmadim... Toʻliq boʻlmagan matn buyrugʻini yengadigan robotning mustahkamlovchi oʻrganishi va Bayes xulosasi

> Kamtarin robot laboratoriyasi · [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) taqdimot sharhi (2026-02-28 tushdan keyingi 3-sessiya, [taqdimot jadvali](https://songys.github.io/2026Langcon/schedule.html))

To'liq bo'lmagan buyruq (imloviy xato · xira belgi · pichirlash) olgan robot zoʻrlab harakat qilmasligini, ishonchi past boʻlsa soʻrashini koʻrsatuvchi loyiha noutexnik oʻquvchi uchun interaktiv sharhda 9 bob (36 ta kichik bob)da tushuntirilgan. Doktor · yordamchi Haru · Meva pashshasi tadqiqotchisi · AbaBot yetakchilik qiladi; yordamchi Sia · Moa va nashr etilmagan oila a'zolari X1~X3 ham ishtirok etadi.

- Sayt: https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html
- Toifa: www.ahnboat.xyz katalogi › **Articles & Presentations** › **Ilmiy konferensiya taqdimotlari** › AI·robot
- Ombor: https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- Shuningdek koʻring: [Mashinaviy oʻqitish modellari katalogi](https://adminmrobo.github.io/machine_learning_model_atlas/) · [Neyron tarmoq tuzilmalari katalogi](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (6-0 da mustahkamlovchi oʻrganish bilan solishtirilgan)
- Asl maʼlumot: Ahn Sangsun, «Toʻliq boʻlmagan buyruqni toʻldirish uchun mustahkamlovchi oʻrganish modelini qoʻllash», Langcon 2026 taqdimot materiali (2026-02-28 nashri)

Muallif · Ahn Sangsun (www.ahnboat.xyz) · (M-Robo kompaniyasi) rahbari

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet tilidagi variantda koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovchi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda, brauzer tili qoʻllanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda toʻgʻridan ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija

| bob | Fayllar | o‘rta bob |
|---|---|---|
| Mundarija | `index.html` | 3 qatorli xulosa · qahramonlar · katta manzara · mundarija |
| 1 Nega kamtarin robot kerak | `ch1_why.html` | Uch xavf · gibrid strategiya · Pi Car X tuzilmasi · 3 bosqichli quvur |
| 2 Bosqich 01 Matn intellekti | `ch2_text.html` | Maʼlumot yaratish · maʼno masofasi va 0.40 chegarasi · lugʻat + AI gibridi · 99% aniqlikning xayoli (xiyonat) |
| 3 Bosqich 02 Tasvir intellekti | `ch3_image.html` | Harfni rasmga aylantirish · shrift maʼlumotlar toʻplami · tasniflash modeli natijalari |
| 4 Bosqich 03 Kamera intellekti | `ch4_camera.html` | Kuchsiz va kuchli ifloslanish · aralash oʻrganish va pasayish egri chizigʻi · Bayes 90·70 siyosati |
| 5 Bosqich 04 Ovoz intellekti | `ch5_voice.html` | Toʻlqin va spektrogramma · maʼlumot toʻplami 1~3 · natija (48.0%) · uch sezgi birlashmasi |
| 6 Kamtarlikni mukofot bilan oʻrgatish | `ch6_rl.html` | Mustahkamlovchi oʻrganish nimasi bilan farq qiladi (mashinaviy oʻqitish va neyron tarmoq katalogi bilan solishtirish) · asoslari (yuguruvchi robot) · ikki mukofot jadvali · Hammadan aqlli tanlov · chegara 3D xaritasi · teskari tekshiruv |
| 7 Virtualdan realga | `ch7_sim2real.html` | Toʻrt daraja · PyGame simulyatori · Pi Car X Sim-to-Real · maʼlumot oqimi |
| 8 Xulosa · ilova | `ch8_appendix.html` | Qoʻllanish va 8 haftalik yoʻl xaritasi · toʻrtta ilova kodi · texnologik stek va takrorlanuvchanlik |
| 9 Oʻzingiz sinab koʻring · 3D virtual yuguruvchi | `ch9_general.html` | Amaliy qoʻllanma: nimani oʻqitamiz · tayyorgarlik · oʻqitish · video va panel · mukofotni oʻzgartirish (manba kod `code/ch9_humanoid/`, rasm va videolar kutilayotgan ekran) |

## Papka

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **code/ eslatmasi** Asl daftarda boʻlgan Google API kaliti toza nusxadan olib tashlangan. Ishga tushirish uchun oʻz kalitingizni `GOOGLE_API_KEY` muhit oʻzgaruvchisiga qoʻying.

## Raqamlarni belgilash tamoyili

Taqdimot jadvallari va rasmlaridan olingan qiymatlar "taqdimot materialidagi qiymat", bu sahifa tajribalari "tushuntirish uchun" deb alohida belgilangan. Taqdimot 12-sahifasidagi xulosa grafigi (RandomForest gʻolib belgisi) va yakuniy baholash jadvali (oʻrtacha mukofot boʻyicha 1-oʻrin Logistic 0.4) bir-biridan farq qilishi 6-3 da yozilgan.

Kod ishga tushirish yozuvlaridan olingan qiymatlar "haqiqiy kod asosida" va "kod ijrosi" deb belgilangan. Taqdimot grafigi (CNN) va yuklangan kod (MLP) modeli boshqa boʻlgani uchun 4-2 da alohida chizilgan; simulyatorning daraja chegaralari (ijro 0.40 · daraja 85%/60%) va inkor gapli ijro misollari 7-1·7-2 da.

## Mualliflik huquqi

Qahramonlar nomi, sozlamalari va rasmlarining mualliflik huquqi Ahn Sangsunga tegishli va ruxsatsiz ishlatilishi mumkin emas.

---

<a id="ru"></a>

# Не расслышал... Обучение с подкреплением и байесовский вывод для робота, который справляется с неполными текстовыми командами

> Лаборатория скромного робота · Разбор доклада на [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) (2026-02-28, дневная сессия 3, [расписание докладов](https://songys.github.io/2026Langcon/schedule.html))

Цикл из 9 глав (36 подразделов) с интерактивными объяснениями для неспециалистов о роботе, которого неполные команды (опечатки, размытые буквы, невнятная речь) не заставляют действовать наугад, а при низкой уверенности побуждают переспрашивать. Ведут Доктор, ассистент Хару, Исследователь-дрозофила и АбаБот, а также выступают стажёрки Сия и Моа и секретные члены команды X1–X3.

- Сайт: https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html
- Раздел: каталог www.ahnboat.xyz › **Articles & Presentations** › **Доклады на конференциях** › ИИ и роботы
- Репозиторий: https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- Смотрите также: [Атлас моделей машинного обучения](https://adminmrobo.github.io/machine_learning_model_atlas/) · [Атлас структур нейросетей](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (сравнение с обучением с подкреплением в 6-0)
- Первоисточник: Ahn Sangsun, «Применение моделирования на основе обучения с подкреплением для восполнения неполных команд», материалы доклада на Langcon 2026 (редакция от 2026-02-28)

Автор · Ан Сан Сун (www.ahnboat.xyz) · генеральный директор M-Robo

## Язык

Этот цикл доступен на корейском языке и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется переведённая версия. Если открыт адрес перевода, страница открывается как есть.
- Добавив к адресу `?lang=en`, можно сразу открыть нужный язык.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## Оглавление

| Глава | Файлы | подглава |
|---|---|---|
| Оглавление | `index.html` | Три строки · персонажи · общая картина · оглавление |
| 1 Почему скромный робот | `ch1_why.html` | Три риска · гибридная стратегия · структура Pi Car X · конвейер в три этапа |
| 2 Курс 01 Текстовый интеллект | `ch2_text.html` | Создание данных · семантическое расстояние и порог 0,40 · гибрид словарь + ИИ · иллюзия точности 99% (предательство) |
| 3 Курс 02 Визуальный интеллект | `ch3_image.html` | Буквы как картинки · набор шрифтов · отчёт модели классификации |
| 4 Курс 03 Интеллект камеры | `ch4_camera.html` | Слабое и сильное загрязнение · обучение на смеси и кривая падения · байесовская политика 90·70 |
| 5 Курс 04 Голосовой интеллект | `ch5_voice.html` | Волна и спектрограмма · наборы данных 1–3 · отчёт (48,0%) · слияние трёх чувств |
| 6 Учим скромности наградами | `ch6_rl.html` | Чем отличается обучение с подкреплением (сравнение с атласами машинного обучения и нейросетей) · основы обучения с подкреплением (бегущий робот) · две таблицы наград · турнир «Умнейший в мире» · 3D-карта порога · проверка «наоборот» |
| 7 От виртуального к реальному | `ch7_sim2real.html` | Четыре класса · симулятор PyGame · Sim-to-Real Pi Car X · поток данных |
| 8 Заключение · приложения | `ch8_appendix.html` | Применение и 8-недельная дорожная карта · четыре приложения с кодом · технологический стек и воспроизводимость |
| 9 Попробуйте сами · 3D-бегун-виртуал | `ch9_general.html` | Практическое руководство: что обучаем · подготовка · обучение · видео и панель · меняем награды (исходный код `code/ch9_humanoid/`, картинки и видео — ожидаемые экраны) |

## Папка

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **Примечание к code/** Ключ Google API, бывший в исходных ноутбуках, из очищенной версии удалён. Для запуска вставьте свой ключ в переменную окружения `GOOGLE_API_KEY`.

## Принцип обозначения чисел

Значения из таблиц и рисунков доклада отмечены как «значения из материалов доклада», а экспериментальные значения этой страницы — как «для пояснения». Различие между сводным графиком доклада (слайд 12, победитель RandomForest) и итоговой таблицей оценок (средняя награда, 1-е место Logistic 0,4) описано в 6-3.

Значения, взятые из журнала выполнения кода, помечены как «по коду» и «выполнение кода». График доклада (CNN) и загруженный код (MLP) — разные модели, поэтому в 4-2 они нарисованы отдельно. Границы классов симулятора (порог 0,40 · классы 85%/60%) и пример отрицательной формулировки — в 7-1 и 7-2.

## Авторское право

Авторские права на имена персонажей, их описания и изображения принадлежат Ан Сан Суну. Без разрешения их использовать нельзя.

---

<a id="vi"></a>

# Xin lỗi, tôi nghe chưa rõ... Học tăng cường và suy luận Bayes của robot vượt qua lệnh văn bản không hoàn chỉnh

> Phòng thí nghiệm robot khiêm tốn · Giải thích bài trình bày [Langcon 2026 — From Text to Action](https://songys.github.io/2026Langcon/) (2026-02-28 phiên chiều 3, [Lịch trình](https://songys.github.io/2026Langcon/schedule.html))

Dự án làm cho robot nhận lệnh không hoàn chỉnh (lỗi chính tả · chữ mờ · lí nhí) không cố di chuyển miễn cưỡng mà hỏi lại khi độ tin cậy thấp, được trình bày qua 9 chương giải thích tương tác (36 mục) dành cho người không chuyên. Tiến sĩ · trợ lý Haru · nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt, cùng thực tập sinh Sia · Moa và các nhân vật X1~X3 chưa công bố.

- Trang: https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html
- Phân loại: danh mục www.ahnboat.xyz › **Articles & Presentations** › **Bài trình bày hội nghị** › AI·Robot
- Kho mã: https://github.com/adminmrobo/Reinforcement-Learning-lab_project_01
- Xem thêm: [Sách tra mô hình học máy](https://adminmrobo.github.io/machine_learning_model_atlas/) · [Sách tra cấu trúc mạng nơ-ron](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) (so sánh học tăng cường ở 6-0)
- Tài liệu gốc: Ahn Sangsun, 「Ứng dụng mô hình hóa học tăng cường để bổ sung lệnh không hoàn chỉnh」, tài liệu trình bày Langcon 2026 (bản 2026-02-28)

Biên soạn · Ahn Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo

## Ngôn ngữ

Chương trình này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là một ngôn ngữ được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/Reinforcement-Learning-lab_project_01/index.vi.html) |
<!-- /i18n:langtable -->

## Mục lục

| Chương | Tệp | Mục nhỏ |
|---|---|---|
| Mục lục | `index.html` | Tóm tắt 3 dòng · Nhân vật · Bức tranh tổng thể · Mục lục |
| 1 Vì sao robot phải khiêm tốn | `ch1_why.html` | Ba rủi ro · Chiến lược lai · Cấu trúc Pi Car X · Pipeline 3 bước |
| 2 Khóa 01 Trí tuệ văn bản | `ch2_text.html` | Tạo dữ liệu · Khoảng cách ngữ nghĩa và ngưỡng 0.40 · Lai từ điển + AI · Ảo tưởng độ chính xác 99% (phản bội) |
| 3 Khóa 02 Trí tuệ hình ảnh | `ch3_image.html` | Biến chữ thành hình · Bộ dữ liệu font · Bảng điểm mô hình phân loại |
| 4 Khóa 03 Trí tuệ camera | `ch4_camera.html` | Nhiễm bẩn nhẹ·nặng · Học trộn và đường suy giảm · Chính sách Bayes 90·70 |
| 5 Khóa 04 Trí tuệ âm thanh | `ch5_voice.html` | Sóng âm và phổ · Bộ dữ liệu 1~3 · Bảng điểm (48.0%) · Gộp ba cảm biến |
| 6 Dạy sự khiêm tốn bằng phần thưởng | `ch6_rl.html` | Học tăng cường khác gì (so sánh với sách tra học máy·mạng nơ-ron) · Cơ bản học tăng cường (robot chạy) · Hai bảng phần thưởng · Đại hội trí tuệ thiên hạ đệ nhất · Bản đồ 3D ngưỡng · Kiểm chứng ngược |
| 7 Từ ảo đến thật | `ch7_sim2real.html` | Bốn hạng · Mô phỏng PyGame · Sim-to-Real Pi Car X · Luồng dữ liệu |
| 8 Kết · phụ lục | `ch8_appendix.html` | Ứng dụng và lộ trình 8 tuần · Bốn đoạn mã phụ lục · Ngăn xếp kỹ thuật và khả năng tái lập |
| 9 Tự thử · vận động viên ảo 3D | `ch9_general.html` | Hướng dẫn thực hành: học cái gì · chuẩn bị · huấn luyện · video và bảng điều khiển · thử đổi phần thưởng (mã nguồn `code/ch9_humanoid/`, hình·video là màn hình dự kiến) |

## Thư mục

```
index.html, ch1~ch8 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
assets/                      데이터 예시 그림·음성, 음성 변환기 화면
media/                       시뮬레이터 영상 2편 (화면 일부만 잘라 냄), 9장 예상 화면 그림·영상(연구실이 그린 그림), 실습 짧은 실행 결과 + 포스터
img/                         표지 그림 자리 (cover_00~09.webp를 넣으면 대체 표지 대신 보임)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(Genspark용) · 이미지 명세서
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 매일 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
code/                        실제 구현 코드 정리본 (노트북 6개, .py 2개, requirements.txt, data/ CSV 5개), ch9_humanoid/ 9장 실습 코드 4개
```

> **Lưu ý code/** Khóa API Google có trong notebook gốc đã được xóa khỏi bản tổng hợp. Để chạy, hãy đặt khóa của bạn vào biến môi trường `GOOGLE_API_KEY`.

## Nguyên tắc hiển thị số

Giá trị lấy từ bảng và hình của bài trình bày được ghi là "giá trị bài trình bày", còn giá trị thí nghiệm do trang này tạo ra được ghi riêng là "minh họa". Sự khác nhau giữa biểu đồ tóm tắt slide 12 (đánh dấu RandomForest thắng) và bảng đánh giá cuối (phần thưởng trung bình cao nhất Logistic 0.4) được ghi ở 6-3.

Giá trị lấy từ nhật ký chạy mã được ghi là "theo mã thực tế" · "chạy mã". Biểu đồ bài trình bày (CNN) và mã đã tải lên (MLP) khác mô hình nên được vẽ riêng ở 4-2; ngưỡng hạng của mô phỏng (chạy 0.40 · hạng 85%/60%) và các ví dụ phủ định được nêu ở 7-1·7-2.

## Bản quyền

Tên nhân vật, thiết lập và hình vẽ thuộc bản quyền của Ahn Sangsun, không được sử dụng khi chưa có sự cho phép.
