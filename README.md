# Изображения для ВКР: токенизированная краудфандинговая платформа

Публичный репозиторий с диаграммами и скриншотами для презентации.

**Base URL для raw-доступа:**
```
https://raw.githubusercontent.com/artemdost/vkr-crowdfund-images/main/
```

---

## Для презентации (приоритет)

### Слайд 2 — Актуальность
- `market_chart.png` — динамика глобального и российского рынков краудфандинга
- `ishikawa_a1.png` — диаграмма Исикавы: системные проблемы Web2-краудфандинга

### Слайд 5 — Результаты глав 1-2
- `mendelow_matrix.png` — матрица стейкхолдеров (Power-Interest Grid)
- `guggenberger_matrix.png` — покрытие 7 принципов Guggenberger существующими решениями
- `bpmn/bpmn_as_is_l1.png` — BPMN AS-IS Web2-краудфандинга (уровень L2)
- `bpmn/bpmn_to_be_l1.png` — BPMN TO-BE токенизированной платформы (уровень L2)

### Слайд 6 — Результаты главы 3 (АРХИТЕКТУРА + ПРОТОТИП)
- `concept_architecture.png` — **главная диаграмма** концептуальной архитектуры
- `component_diagram.png` — компонентная диаграмма (Frontend / Backend / Blockchain)
- `class_diagram_contracts.png` — диаграмма классов смарт-контрактов
- `state_campaign.png` — конечный автомат кампании
- `proto_home.png` — каталог кампаний (скриншот)
- `proto_project_active.png` — активная кампания с голосованием (скриншот)

---

## Все диаграммы

### Архитектура и компоненты
| Файл | Описание |
|---|---|
| `concept_architecture.png` | Концептуальная архитектура платформы |
| `component_diagram.png` | Компонентная диаграмма |
| `deployment_diagram.png` | Диаграмма развёртывания |
| `class_diagram_contracts.png` | Диаграмма классов смарт-контрактов |

### Поведение и взаимодействие
| Файл | Описание |
|---|---|
| `state_campaign.png` | Конечный автомат кампании |
| `state_milestone.png` | Конечный автомат этапа |
| `sequence_invest.png` | UML Sequence: инвестирование |
| `sequence_vote.png` | UML Sequence: голосование |
| `sequence_payout.png` | UML Sequence: выплата |
| `use_case_g1.png` | Use Case целевой платформы |

### Данные
| Файл | Описание |
|---|---|
| `er_e1.png` | ER-диаграмма модели данных |

### BPMN-модели (папка `bpmn/`)
| Файл | Описание |
|---|---|
| `bpmn_as_is_l0.png` | AS-IS, уровень L1 (Descriptive) |
| `bpmn_as_is_l1.png` | AS-IS, уровень L2 (Analytical) |
| `bpmn_to_be_l0.png` | TO-BE, уровень L1 (Descriptive) |
| `bpmn_to_be_l1.png` | TO-BE, уровень L2 (Analytical) |

### Специализированные BPMN (перспективные типы контрактов)
| Файл | Описание |
|---|---|
| `bpmn_debt_lifecycle.png` | DebtCrowdFund: долговая модель |
| `bpmn_dividend_lifecycle.png` | DividendCrowdFund: дивидендная модель |
| `bpmn_growth_lifecycle.png` | GrowthCrowdFund: модель роста |
| `bpmn_revshare_lifecycle.png` | RevenueShareCrowdFund: доля в выручке |

### Анализ
| Файл | Описание |
|---|---|
| `ishikawa_a1.png` | Диаграмма Исикавы: проблемы Web2-краудфандинга |
| `mendelow_matrix.png` | Матрица Mendelow стейкхолдеров |
| `guggenberger_matrix.png` | Покрытие 7 принципов Guggenberger |
| `market_chart.png` | Динамика рынков краудфандинга |
| `crowdfunding_actors.png` | Схема участников краудфандинга |

### Прототип (скриншоты)
| Файл | Описание |
|---|---|
| `proto_home.png` | Каталог кампаний |
| `proto_register.png` | Форма регистрации |
| `proto_login.png` | Форма входа |
| `proto_project_funding.png` | Кампания в состоянии Funding |
| `proto_project_active.png` | Кампания в состоянии Active с голосованием |
| `proto_project_completed.png` | Завершённая кампания |
| `proto_create.png` | Форма создания кампании |
| `proto_dashboard.png` | Панель управления автора |
| `proto_profile.png` | Личный кабинет инвестора |
| `wireframe_screens.png` | Wireframe интерфейса |

---

## Использование в Claude Design

Скопируйте raw-URL нужной картинки:

```
https://raw.githubusercontent.com/artemdost/vkr-crowdfund-images/main/proto_home.png
https://raw.githubusercontent.com/artemdost/vkr-crowdfund-images/main/concept_architecture.png
https://raw.githubusercontent.com/artemdost/vkr-crowdfund-images/main/bpmn/bpmn_to_be_l1.png
```

Вставьте URL туда, где Claude Design ожидает изображение.

---

## Ссылки

- Основной репозиторий работы (приватный): `artemdost/vkr-crowdfund-platform`
- Автор: Достоев А. В., НИУ ВШЭ Нижний Новгород, 22БИ
