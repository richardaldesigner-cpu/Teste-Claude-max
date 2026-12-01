# Recon map: GigU (Android + iOS)

Scope: core loop completo — avaliação de ofertas de corrida em tempo real (Cherry Picker), cálculo de lucro líquido, histórico de ofertas, configuração de metas e despesas do veículo
For: motoristas de app (Uber, Lyft, DoorDash, GrubHub, Uber Eats) que querem maximizar ganhos por corrida
Date: 2026-12-01

## Sources

| # | source | URL | notes |
| --- | --- | --- | --- |
| 1 | Google Play listing | https://play.google.com/store/apps/details?id=co.gigu.app | screenshots, descrição, reviews (53K+), 4.5 estrelas |
| 2 | Apple App Store | https://apps.apple.com/us/app/gigu-drive-smart-earn-more/id6775593538 | preços de assinatura, descrição iOS |
| 3 | Site oficial | https://gigu.app/us | landing page, posicionamento, features |
| 4 | Help center (setup) | https://gigu.app/help/setup-copilot-cherry-picker | setup do Cherry Picker, permissões |
| 5 | Blog oficial (Net Profit) | https://gigu.app/us/blog/new-net-profit-calculator-know-how-much-you-really-earn-on-every-trip | detalhes do calculador de lucro |
| 6 | Review The Rideshare Guy | https://therideshareguy.com/gigu-app-review/ | review independente detalhado |
| 7 | PR: lançamento EUA | https://www.prweb.com/releases/gigu-expands-to-the-us-market-with-brazils-most-popular-vehicle-app-to-boost-gig-workers-earnings-and-safety-302453580.html | origem Brasil, posicionamento |
| 8 | PR: Profit Calculator | https://www.prweb.com/releases/gigu-launches-profit-calculator-to-combat-gig-economys-transparency-crisis-and-boost-drivers-business-acumen-302534238.html | funcionalidades do calculador |
| 9 | PR: Net Profit integrado | https://www.prweb.com/releases/gigu-integrates-net-profit-calculator-into-its-app-giving-gig-drivers-real-time-visibility-into-what-they-actually-earn-302694309.html | integração com Cherry Picker |
| 10 | PR: Cherry Picker Game | https://www.prweb.com/releases/gigus-free-cherry-picker-game-lets-anyone-experience-life-as-a-gig-driver-302542812.html | gamificação, simulação |
| 11 | PR: free + iOS | https://www.prweb.com/releases/gigu-makes-its-driver-profit-tools-free-across-the-us-and-launches-on-iphone-for-the-first-time-302891180.html | expansão gratuita, lançamento iOS |

## Core loop

O motorista abre o app de corrida (Uber, Lyft etc.), uma oferta aparece na tela, o GigU lê a oferta via Accessibility Services, calcula lucro líquido em tempo real, classifica verde/amarelo/vermelho baseado nas metas pessoais do motorista, e anuncia o resultado por voz — tudo em ~1 segundo, sem o motorista tirar os olhos da estrada.

## Screens

| ID | screen | route / how to reach | purpose | key components | states seen |
| --- | --- | --- | --- | --- | --- |
| S01 | Splash / Welcome | app launch (first time) | onboarding, branding | logo, tagline, CTA "Get Started" | first launch, returning user (skip) |
| S02 | Sign Up / Login | S01 -> "Get Started" | criar conta | email input, Google sign-in, terms checkbox | empty, filled, error (email inválido), loading |
| S03 | Trial Activation | após signup | ativar período de teste gratuito | trial banner, pricing info, CTA "Start Free Trial" | trial available, trial active, trial expired |
| S04 | Platform Selection | onboarding flow | selecionar plataformas usadas | toggles/checkboxes (Uber, Lyft, DoorDash, GrubHub, Uber Eats, Empower) | none selected, some selected |
| S05 | Vehicle & Expenses Setup | onboarding flow | inserir dados do veículo e custos operacionais | form fields (fuel cost/km, maintenance, insurance, platform fees, tax rate) | empty, partially filled, complete |
| S06 | Goals Setup | onboarding flow | definir metas de ganho mínimo | sliders/inputs (min $/mile, min $/hour, min $/trip), "Help me calculate" link | empty, configured |
| S07 | Permissions Setup | onboarding flow | conceder permissões necessárias | permission cards (Accessibility, Overlay, Notifications, Battery optimization), status badges | all pending, partial, all granted |
| S08 | Home / Dashboard | tab bar -> Home | visão geral: status do Copilot, resumo do dia | Copilot toggle ON/OFF, stats cards (trips today, earnings, avg $/hr), quick actions | Copilot on, Copilot off, no trips yet, with trips |
| S09 | Cherry Picker Overlay | aparece sobre app de corrida quando oferta detectada | avaliar oferta em tempo real | color badge (green/yellow/red), $/mile, $/hour, $/trip, net profit, pickup distance, timer | green offer, yellow offer, red offer, loading/analyzing |
| S10 | Offer Detail (expanded) | tap no overlay S09 | detalhes completos da oferta | mapa miniatura, breakdown de custos, profit vs expenses bar, "Simulate Higher Earnings" slider | with map, without map |
| S11 | Offer History | tab bar -> History | revisar ofertas anteriores | list view com cards (date, platform, grade, earnings), filters (by platform, by grade, by date) | empty, populated, filtered |
| S12 | Offer History Detail | tap em item na S11 | detalhes de uma oferta passada | screenshot salvo, grade, all metrics, timestamp | with screenshot, without screenshot |
| S13 | Net Profit Calculator | tab bar ou section no Home | calcular lucro real de um período | inputs (gross earnings), auto-deductions (gas, maintenance, insurance, fees, taxes), result card | empty, calculated, simulated |
| S14 | Cherry Picker Settings | Settings -> Cherry Picker | ajustar thresholds e indicadores | sliders ($/mile, $/hour, $/min), toggles (which indicators to show on overlay), color preview | default, customized |
| S15 | Expenses Settings | Settings -> Expenses | editar custos operacionais | editable fields (fuel, maintenance, insurance, fees, tax %), save button | default, edited |
| S16 | Notification & Voice Settings | Settings -> Notifications | configurar alertas de voz e notificações | toggles (voice announcements, notification sound, vibration), voice speed/language | all on, selective, all off |
| S17 | Account & Subscription | Settings -> Account | gerenciar conta e assinatura | profile info, subscription status, plan details, cancel/upgrade CTAs | free trial, active sub, expired |
| S18 | Copilot Status | persistent service notification (Android) | mostrar que o serviço está rodando | mini badge, "Copilot active", tap to open app | active, paused |
| S19 | Accessibility Permission Guide | S07 -> tap Accessibility | guia passo-a-passo para ativar permissão | step-by-step instructions, deep link to phone settings, screenshots por fabricante (Samsung, Xiaomi) | not granted, granted |
| S20 | Help / Support | Settings -> Help | FAQ e contato com suporte | FAQ accordion, contact form/chat, links | collapsed, expanded |

## Flows

```
F01 Onboarding (primeiro uso)
    S01 -> S02 -> S03 -> S04 -> S05 -> S06 -> S07 -> S08
    happy path clicks: 8
    edge: signup falha, email já registrado, pula setup de expenses, 
          permissão negada, fabricante sem opção direta de Accessibility

F02 Avaliar oferta de corrida (core loop)
    [App de corrida] -> S09 (overlay automático) -> aceitar/rejeitar no app de corrida
    happy path clicks: 0 (passivo — overlay aparece automaticamente)
    edge: oferta desaparece antes da análise, overlay não detecta oferta (bug Uber/Lyft), 
          app de corrida atualiza layout quebrando leitura, timer expira

F03 Expandir detalhes da oferta
    S09 -> S10 -> voltar para app de corrida
    happy path clicks: 2
    edge: mapa não carrega, dados incompletos da oferta

F04 Simular ganhos maiores
    S10 -> ajustar slider "Simulate Higher Earnings" -> ver novo threshold -> aplicar
    happy path clicks: 3
    edge: slider em valor irreal, conflito com metas existentes

F05 Consultar histórico de ofertas
    S08 -> S11 -> S12
    happy path clicks: 3
    edge: histórico vazio (primeiro dia), filtros sem resultados, 
          screenshot não capturado

F06 Calcular lucro líquido do período
    S08 -> S13 -> inserir ganhos brutos -> ver resultado
    happy path clicks: 3
    edge: despesas não configuradas (redireciona para S15), 
          ganhos brutos = 0

F07 Ajustar metas e thresholds do Cherry Picker
    S08 -> Settings -> S14 -> ajustar sliders -> salvar
    happy path clicks: 4
    edge: metas muito altas (tudo fica vermelho), 
          metas muito baixas (tudo verde, perde utilidade)

F08 Configurar despesas do veículo
    S08 -> Settings -> S15 -> editar valores -> salvar
    happy path clicks: 4
    edge: valores zerados, moeda diferente, 
          mudança retroativa afeta histórico

F09 Ativar/desativar Copilot
    S08 -> toggle Copilot ON/OFF
    happy path clicks: 1
    edge: permissões revogadas pelo sistema (precisa redirecionar para S07),
          bateria baixa desativa serviço em background

F10 Gerenciar assinatura
    S08 -> Settings -> S17 -> upgrade/cancel
    happy path clicks: 3
    edge: trial expirado sem aviso claro, 
          dificuldade para encontrar opção de cancelar,
          redirecionamento para Google Play/App Store para billing
```

## Components

| component | variants | states | used on |
| --- | --- | --- | --- |
| Button | primary, secondary, ghost, danger | default, pressed, disabled, loading | all |
| Color Grade Badge | green, yellow, red | static, pulsing (new offer) | S09, S10, S11, S12 |
| Metric Card | small (overlay), medium (dashboard), large (detail) | loading, populated | S08, S09, S10, S13 |
| Slider | goals, simulation, settings | default, dragging, snapped | S06, S10, S14 |
| Toggle Switch | on/off | on, off, disabled | S04, S08, S14, S16 |
| Stat Row | single metric, comparison | default, highlighted | S08, S11, S13 |
| Offer Card | compact (list), expanded (detail) | green, yellow, red, loading | S11, S12 |
| Permission Card | accessibility, overlay, notification, battery | pending, granted, denied | S07, S19 |
| Platform Badge | Uber, Lyft, DoorDash, GrubHub, UberEats, Empower | selected, unselected | S04, S11, S14 |
| Overlay Window | compact, expanded | visible, hidden, animating | S09, S10 |
| Input Field | text, number, currency, email | empty, filled, error, focused | S02, S05, S06, S15 |
| Nav Tab Bar | 3-4 tabs (Home, History, Calculator, Settings) | active, inactive | S08, S11, S13 |
| FAQ Accordion | single | collapsed, expanded | S20 |
| Trial Banner | countdown, upgrade | active trial, expiring soon, expired | S03, S08, S17 |
| Toast / Snackbar | success, error, info | visible, dismissing | all |
| Profit Breakdown Bar | income vs expenses | default, simulated | S10, S13 |
| Voice Announcement | — | speaking, idle | S09 (audio, não visual) |

## Inferred data model

```
User            id, email, name, auth_provider (email|google), created_at, 
                country, language, timezone
                evidence: S02 signup, S17 account
                confidence: high

Subscription    id, user_id, plan (free_trial|monthly|quarterly|annual), 
                status (active|expired|cancelled), trial_start, trial_end, 
                started_at, expires_at, store (google_play|app_store)
                evidence: S03 trial, S17 subscription management, App Store tiers
                confidence: high

Vehicle         id, user_id, fuel_cost_per_km, maintenance_cost_per_km, 
                insurance_monthly, platform_fee_pct, tax_rate_pct
                evidence: S05 expenses setup, S15 expenses settings
                confidence: high

Goals           id, user_id, min_per_mile, min_per_hour, min_per_trip,
                updated_at
                evidence: S06 goals setup, S14 cherry picker settings
                confidence: high

Platform        id, name (uber|lyft|doordash|grubhub|ubereats|empower), 
                icon, active
                evidence: S04 platform selection, S11 filter by platform
                confidence: high

UserPlatform    id, user_id, platform_id, enabled
                evidence: S04 toggles
                confidence: high

TripOffer       id, user_id, platform_id, detected_at, 
                pickup_location, dropoff_location, distance_miles,
                estimated_duration_min, gross_pay, tip_estimate,
                cost_fuel, cost_maintenance, cost_insurance, cost_fees, cost_tax,
                net_profit, per_mile, per_hour, per_minute,
                grade (green|yellow|red), screenshot_path,
                accepted (boolean|null)
                evidence: S09 overlay, S10 detail, S11 history, S12 screenshot
                confidence: high

CherryPickerConfig  id, user_id, show_per_mile (bool), show_per_hour (bool),
                    show_per_minute (bool), show_net_profit (bool),
                    voice_enabled (bool), voice_speed, voice_language
                    evidence: S14 settings, S16 voice settings
                    confidence: medium

ProfitCalculation   id, user_id, period_start, period_end, gross_earnings,
                    total_fuel, total_maintenance, total_insurance, 
                    total_fees, total_tax, net_profit
                    evidence: S13 calculator
                    confidence: medium
```

Relationships: User 1-1 Vehicle, User 1-1 Goals, User 1-1 Subscription, User 1-1 CherryPickerConfig, User n-n Platform (via UserPlatform), User 1-n TripOffer, User 1-n ProfitCalculation, Platform 1-n TripOffer

## Feature matrix

See `features.csv`. Must: 18, should: 10, could: 8, skip: 3.

## Out of scope (cannot or should not be cloned)

- **Base de usuários e reviews existentes** — rede e reputação do GigU no Brasil e EUA
- **Dados proprietários de precificação das plataformas** — Uber, Lyft etc. não expõem APIs públicas para ofertas
- **Parcerias com plataformas de corrida** — qualquer integração oficial/parceria comercial
- **Cherry Picker Game (gamificação standalone)** — produto de marketing separado, não core
- **Marca, nome e identidade visual do GigU** — será substituída na fase de branding
- **Histórico de ofertas dos usuários existentes** — dados proprietários

## Size

Screens 20, flows 10, entities 8. Hard parts: leitura de ofertas via Accessibility Services (parsing de tela de múltiplos apps que mudam layout sem aviso), serviço em background persistente no Android sem ser morto pelo OS, overlay flutuante sobre outros apps, processamento em <1s para não perder o timer da oferta. Size: **M** (algumas semanas — o core é um serviço Android com overlay e Accessibility, não um app CRUD convencional).
