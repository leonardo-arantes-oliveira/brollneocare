# Tutorial Completo do Zero: Como Usar o Google Flow Atualizado para Criar o Vídeo da Neocare

Este guia foi mapeado diretamente na **interface atual em português do seu Google Flow (`flow.google.com`)**, onde você tem **1.050 créditos** disponíveis no plano **PRO**.

---

## Parte 1: Pasta Única Pronta para Upload (`Ctrl + A`)

Além de manter todas as **originais intactas** em [carrossel](file:///c:/Users/leonardo/Music/neocare/estudo-estilo/carrossel) e as **editadas** em [assets](file:///c:/Users/leonardo/Music/neocare/estudo-estilo/assets), montei uma pasta unificada já na ordem exata do roteiro (`cena_01` a `cena_10`) para você subir todas de uma só vez na Biblioteca do Flow:

📂 **Pasta pronta:** [prontas-para-flow](file:///c:/Users/leonardo/Music/neocare/estudo-estilo/prontas-para-flow)
1. `cena_01_fachada_dia.jpg` *(Original da fachada)*
2. `cena_02_placa_entrada.jpg` *(Original da placa bronze)*
3. `cena_03_lounge_geral_clean.jpg` *(Limpa — sem extintor e TV desligada)*
4. `cena_04_sala_espera_janelas_clean.jpg` *(Limpa — sem extintor à direita)*
5. `cena_05_balcao_recepcao_logo.jpg` *(Original do balcão e mármore com logo dourada)*
6. `cena_06_espaco_kids_led.jpg` *(Original do Espaço Kids iluminado)*
7. `cena_07_macro_planta_revista.jpg` *(Original macro folha e revista)*
8. `cena_08_angulo_interno_3x4_clean.jpg` *(Limpa — sem extintor e sem adesivos)*
9. `cena_09_espaco_cafe_clean.jpg` *(Limpa — sem placa `"LIXO COMUM"` e TV escura espelhada)*
10. `cena_10_fachada_noite_bluehour.jpg` *(Versão Blue Hour / Noite alinhada pixel a pixel com a Cena 01)*

---

## Parte 2: Onde Estava Escondido o "Frames to Video" na Nova Interface do Flow

Na tela inicial rosa (`+ Fluxos rápidos`), o Flow esconde os controles avançados porque o modo **"Agente do Flow" (Automático)** vem ligado por padrão. Para destravar o painel profissional com **`Início` ↔ `Fim` (`Frames`)**:

1. Na tela inicial do `flow.google.com`, clique na aba **`Projetos`** (ao lado de `+ Fluxos rápidos`) e depois em **`+ Novo projeto`**.
2. Feche a barra lateral direita se ela abrir, e olhe para a **caixa escura de prompt na parte inferior da tela**.
3. **O Segredo Principal:** No canto inferior direito da caixa de prompt (logo à esquerda da seta `→`), existe uma **chavinha com ícone de varinha mágica (`Agente do Flow`)**. **DESLIGUE essa chavinha!**
   - Assim que você desliga a varinha, o botão `"Automático"` some e aparecem todos os controles manuais!
4. Clique na pílula de configurações (ex.: `Vídeo · 720p · 8s · x1`) no canto inferior direito da caixa de prompt e ajuste:
   - **Tipo:** **`Vídeo`**
   - **Modo:** **`Frames`** *(isso faz aparecerem os dois quadradinhos **`Início` ↔ `Fim`** em cima do texto!)*
   - **Proporção:** **`16:9`** (Horizontal — para usar com as barras pretas cinematográficas iguais ao vídeo de referência) ou **`9:16`** (Vertical tela cheia).
   - **Quantidade:** **`x1`** *(importantíssimo deixar em `x1` para não gastar créditos em dobro/quádruplo!)*
   - **Família de Modelos:**
     - **`Veo 3.1 - Lite`** (**10 créditos** por vídeo `x1`): Excelente e super econômico para testar o movimento e o enquadramento!
     - **`Omni 1.2 Flash`** (**24 créditos** por vídeo `x1`): Modelo multimodal mais robusto disponível na sua conta para máxima fidelidade final quando quiser refinar um take. *(Com 1.050 créditos, você consegue gerar os 10 takes inteiros gastando apenas 100 a 240 créditos no total!)*

---

## Parte 3: Como Gerar Cada Cena

### 1. Subir Todas as 10 Fotos de Uma Vez na Biblioteca do Projeto
1. Clique no quadradinho **`Início`** (ou em **`📁 Biblioteca +`** no canto superior esquerdo) → clique em **`⬆️ Fazer upload de mídia`**.
2. Navegue até `c:\Users\leonardo\Music\neocare\estudo-estilo\prontas-para-flow`, aperte **`Ctrl + A`** e envie as 10 fotos para a biblioteca do projeto.

### 2. Cenas 01 a 09 (1 Foto por Cena)
1. Clique em **`Início`** e escolha a foto da cena (começando por `cena_01_fachada_dia.jpg`). Se abrir o ajuste de recorte `16:9`, garanta que a logo dourada `"neocare"` esteja inteira dentro do quadro.
2. Deixe o quadradinho **`Fim`** **vazio**.
3. Copie o prompt em inglês daquela cena em [prompts-google-flow-neocare.md](file:///c:/Users/leonardo/Music/neocare/estudo-estilo/prompts-google-flow-neocare.md), cole no campo *"O que você quer criar?"* e clique na seta **`→`**.

### 3. Cena 10 — Gran Finale Dia → Noite (`Início` + `Fim`)
1. Clique em **`Início`** e escolha `cena_01_fachada_dia.jpg`.
2. Clique em **`Fim`** e escolha `cena_10_fachada_noite_bluehour.jpg` (mantenha o recorte `16:9` na mesma altura da primeira).
3. Cole este prompt de ponte luminosa e clique em **`→`**:
```text
Smooth, ultra-stable architectural timelapse and subtle gimbal push-in bridging the daytime start frame to the blue-hour twilight end frame. Sunlight gradually fades into a rich cobalt evening sky while the warm golden halo backlighting behind the "neocare medicina e odontologia 3568-0001" sign, the warm 3000K interior clinic ceiling lights behind the glass curtain wall, the amber entrance wall sconce, and the landscape uplights smoothly illuminate. Zero building morphing, locked typography, fluid natural palm frond movement.
```

---

## Parte 4: Download em 1080p e Edição Final (Estilo Vídeo de Referência)

1. **Upscale / Download:** Ao passar o mouse no vídeo gerado no Flow, clique para baixar (selecione **Upscale para 1080p** nos takes aprovados que vão para a edição final!).
2. **Use apenas os melhores `1.5s a 2.8s` de cada clipe de 8s:** Assim você descarta qualquer oscilação final da IA e mantém o ritmo dinâmico do vídeo estudado.
3. **Na timeline do seu editor (`1080x1920` vertical):**
   - **Mute o áudio da IA** e use apenas música instrumental/cinematográfica crescente.
   - Coloque **`1.0 segundo` de tela preta** após o seu hook inicial antes de abrir a **Cena 01 (Fachada)** em `16:9` centralizada (criando o *letterbox* de cinema).
   - Aplique **Speed Ramp (`1x → 6x` nos últimos 5–6 frames + `6x → 1x` nos primeiros 5 frames seguintes, com Motion Blur ativado)** na transição da Fachada para a Placa (`01 → 02`) e do Balcão para o Espaço Kids (`05 → 06`).
