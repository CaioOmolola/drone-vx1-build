# 🚁 Projeto Drone FPV 5" 6S — Híbrido (Freestyle & Cruzeiro)

Drone FPV de 5 polegadas em arquitetura **6S** projetado para atender dois perfis de voo sem trocar motores ou eletrônica: **20+ minutos de cruzeiro** (com bateria Li-Ion de alta descarga) e **3,5 a 5 minutos de freestyle de alta potência** (com bateria LiPo).

---

## 📋 Especificações Gerais

* **Categoria:** 5 polegadas — *True X* (~205 mm de wheelbase)
* **Arquitetura Elétrica:** 6S (22,2V nominal)
* **Peso Seco Estimado (sem bateria):** ~340g
* **Peso Total de Decolagem (AUW):**
  * Modo Cruzeiro (Li-Ion 6S1P 3000mAh): ~630g (**~21 min de voo**)
  * Modo Freestyle (LiPo 6S 1300mAh): ~550g (**~3,5 a 5 min de voo**)
* **Sistema de Vídeo:** Analógico 5.8GHz (Câmera Micro 19×19mm)
* **Protocolo de Rádio:** ExpressLRS (ELRS) 2.4GHz
* **Estrutura:** Frame de Fibra de Carbono + suportes e proteções impressos em 3D (TPU)

---

## 🛒 Lista de Peças do Drone (BOM)

| Categoria | Peça / Modelo | Especificação Crítica | Peso Est. | Preço Est. (R$) | Status |
| :--- | :--- | :--- | :---: | :---: | :---: |
| **Motores (4x)** | YSIDO SCUD 2208 | **1800KV ou 1950KV** *(não usar 2450KV em 6S)* | ~140g | R$ 370,85 | ⏳ Cotado |
| **Stack (FC + ESC)** | YSIDO F722 + BLS 4-in-1 60A | Furação 30,5×30,5mm (preferir **F722**) | ~35g | R$ 187,59 | ⏳ Cotado |
| **Câmera FPV** | Caddx Ratel 2 V2 | 19×19mm, lente 2.1mm, Super WDR | ~6g | R$ 177,59 | ⏳ Cotado |
| **Frame (Chassi)** | TBS Source One V5 5" *(ou Mark4 V2 5")* | Braços de 5mm, suporte 30,5×30,5mm | ~120g | R$ 145,00 | ⏳ Falta comprar |
| **VTX (Vídeo)** | SpeedyBee TX800 | 5.8GHz, até 800mW, conector MMCX | ~6g | R$ 175,00 | ⏳ Falta comprar |
| **Antena VTX** | Foxeer Lollipop 4 / Rush Cherry | RHCP, conector **MMCX** | ~8g | R$ 65,00 | ⏳ Falta comprar |
| **Receptor (RX)** | RadioMaster RP1 / HappyModel EP1 | ELRS 2.4GHz | ~2g | R$ 105,00 | ⏳ Falta comprar |
| **Módulo GPS** | HGLRC M100 / BZ-181 | Chip M10 (para *GPS Rescue*) | ~8g | R$ 85,00 | ⏳ Falta comprar |
| **Buzzer Autônomo** | JHE42B-S / ViFly Finder 2 | Com bateria interna | ~5g | R$ 55,00 | ⏳ Falta comprar |
| **Hélices 5"** | Gemfan 51433 + Gemfan 5125 | 51433 (*freestyle*) / 5125 (*cruzeiro*) | ~16g | R$ 50,00 | ⏳ Falta comprar |
| **Acessórios** | Smoke Stopper XT60 + Straps 20×250mm | Proteção contra curto na montagem | — | R$ 65,00 | ⏳ Falta comprar |
| **TOTAL (Drone)** | — | — | **~346g** | **R$ 1.481,03** | — |

---

## 🔋 Baterias 6S (Duplo Perfil)

| Perfil | Modelo | Peso Est. | Preço Est. (R$) | Uso Ideal |
| :--- | :--- | :---: | :---: | :--- |
| **Cruzeiro (20+ min)** | Pack Li-Ion 6S1P 18650 (Molicel P30B 3000mAh / 35A) | ~290g | R$ 320,00 | Voo suave de longa duração + manobras moderadas (pousar em 2,8V/célula). |
| **Freestyle (3,5–5 min)** | LiPo 6S 1300mAh (100C ou superior, XT60) | ~210g | R$ 250,00 | Alta potência irrestrita e manobras agressivas (pousar em 3,5V/célula). |
| **TOTAL (Baterias)** | — | — | **R$ 570,00** | — |

---

## 🎮 Equipamentos de Solo & Ferramentas de Bancada

| Categoria | Modelo Recomendado | Preço Est. (R$) | Observação |
| :--- | :--- | :---: | :--- |
| **Rádio Controle** | RadioMaster Pocket (ELRS 2.4GHz) | R$ 480,00 | Compatível direto com RX RP1/EP1. |
| **Óculos FPV** | Eachine EV800D (Analógico com DVR) | R$ 620,00 | Gravação em SD e tela destacável. |
| **Carregador** | ToolkitRC M7 ou iMAX B6AC | R$ 260,00 | Suporte a carregamento balanceado 6S (LiPo/Li-Ion). |
| **Ferro de Solda** | FNIRSI HS-02A (100W, Kit 6 pontas F245) | R$ 260–480 | Pontas K/C2 ideais para XT60 e ESC; alimentável por LiPo em campo. |
| **Impressora 3D** | Creality K1C / Bambu Lab A1 / Ender-3 V3 SE | R$ 1.200–3.600 | Com extrusora *Direct Drive* para peças em TPU (suportes e proteções). |

---

## 📂 Estrutura Recomendada de Pastas no Repositório

```text
/
├── README.md        # Ficha técnica, BOM e roadmap do projeto
├── /hardware        # Diagramas de ligação (wiring) da stack F722
├── /3d-prints       # Arquivos .STL / .3MF dos suportes em TPU (antena, GPS, câmera)
└── /firmware        # Backups do Betaflight (diff all) em arquivos .txt
```

---

## 🗺️ Roadmap de Construção

- [ ] **Fase 1 — Arquitetura e Compras (BOM):** Validar KV dos motores (1800–1950KV), furação da stack (30,5×30,5mm) e fechar pedidos.
- [ ] **Fase 2 — Mecânica e Impressão 3D:** Montar o frame de carbono, fixar motores com trava-rosca e imprimir suportes em TPU (antena, câmera e GPS).
- [ ] **Fase 3 — Eletrônica e Solda:** Estanhar pads com o FNIRSI HS-02A, soldar XT60 + capacitor, motores, câmera, VTX, RX e GPS; testar com **Smoke Stopper**.
- [ ] **Fase 4 — Firmware e Bancada:** Configurar Betaflight (UARTs, sentido dos motores, *failsafe*, *GPS Rescue* e 2 perfis de alerta de bateria: Li-Ion/LiPo). Salvar `diff all` em `/firmware`.
- [ ] **Fase 5 — Maiden Flight e Tuning:** Primeiro voo pairado, checar temperatura dos motores após 30s e ajustar filtros/PIDs conforme necessidade.
