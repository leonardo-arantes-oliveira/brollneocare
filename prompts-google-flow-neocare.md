# Roteiro & Prompts Calibrados para Google Flow (`Veo 3.1 - Lite` & `Omni 1.2 Flash`) — Clínica Neocare
**Base de estilo:** [estudo-animacoes-referencia.md](file:///c:/Users/leonardo/Music/neocare/estudo-estilo/estudo-animacoes-referencia.md)  
**Guardrails aplicados:** [cuidados-anti-erros-alto-padrao.md](file:///c:/Users/leonardo/Music/neocare/estudo-estilo/cuidados-anti-erros-alto-padrao.md)  
**Pasta unificada pronta para uso no Flow:** [prontas-para-flow](file:///c:/Users/leonardo/Music/neocare/estudo-estilo/prontas-para-flow)

> **Calibração Pós-Teste Real no `Veo 3.1 - Lite`:**  
> Todos os 10 prompts abaixo já foram **100% blindados contra "alucinação de equipamento"** — removemos termos físicos como *"3-axis gimbal"*, *"slider"*, *"crane"* e *"cinema lens"* (que faziam o `Veo 3.1 - Lite` desenhar uma câmera física flutuando na frente da cena) e substituímos por instruções puras de trajetória espacial de ponto de vista (*first-person viewpoint motion*) + trava de quadro limpo (*clean unobstructed architectural view*).
>
> **Recomendação de Proporção no Flow:** Como todas as 10 fotos da clínica são **verticais (`4:5`)**, selecione **`9:16` (Vertical)** no Flow para não cortar o topo do prédio, os lustres pendentes nem a placa `"Entrada"` (no editor depois você pode usar em `9:16` tela cheia ou aplicar as barras pretas *letterbox* escolhendo a altura exata do corte!).

---

## CENA 01 — Fachada Imponente (Abertura)
- **Imagem (`Início`):** `cena_01_fachada_dia.jpg` | **`Fim`:** *(vazio)*
- **Tempo usado na edição:** `2.8s` (com *speed-ramp zoom* nos últimos 6 frames).
- **Prompt Blindado:**
```text
Luxury architectural cinematography. Starting from this exact low-angle exterior view of the Neocare clinic facade, the viewpoint glides smoothly and steadily forward toward the building with a subtle, aristocratic 6-degree counter-clockwise tilt upward. Natural afternoon sunlight gleams softly across the metallic gold 3D lettering "neocare medicina e odontologia 3568-0001" on the black vertical slatted cladding. Realistic parallax shift appears in the tall reflective glass curtain wall showing green trees and clear blue sky, while the palm fronds sway very gently in a light breeze. Clean unobstructed view with no people and no objects entering the foreground. Strictly preserve all typography, numbers, logo geometry, and straight vertical architectural lines with zero warping.
```

---

## CENA 02 — Placa Externa de Bronze "neocare Entrada"
- **Imagem (`Início`):** `cena_02_placa_entrada.jpg` | **`Fim`:** *(vazio)*
- **Tempo usado na edição:** `1.4s` (entra desacelerando do *speed-ramp* da Cena 01).
- **Prompt Blindado:**
```text
Close-up architectural detail shot with shallow depth of field. Smooth, slow lateral viewpoint glide from left to right combined with a gentle micro push-in across the dark bronze "neocare medicina e odontologia Entrada" sign mounted on the textured sand-colored wall. As the perspective shifts laterally, natural green tree reflections move organically inside the mirror-polished gold "neocare" inlay letters with a soft sunlight glint. Clean unobstructed frame, strictly preserving every letter, edge, stainless steel mounting screw, and stucco wall texture completely intact without morphing.
```

---

## CENA 03 — Entrada Triunfal no Lounge Principal
- **Imagem (`Início`):** `cena_03_lounge_geral_clean.jpg` | **`Fim`:** *(vazio)*
- **Tempo usado na edição:** `2.5s`.
- **Prompt Blindado:**
```text
High-end clinic interior architectural film. Smooth, floating forward movement gliding slowly down the center aisle between the two cognac-brown leather sofas toward the white reception desk in the background. Subtle 3D parallax separates the wooden side table with reed diffuser sticks in the lower-right foreground, the colorful geometric artwork on the sage-green right wall, and the warm glowing circular pendant lights on the ceiling. Soft natural daylight enters through the black-framed glass windows on the left, casting gentle reflections on the polished porcelain floor. Clean unobstructed room with no people or foreground objects appearing, keeping all furniture and walls rock-solid.
```

---

## CENA 04 — Contraplano Luminoso: Sala de Espera & Janelas de Vidro
- **Imagem (`Início`):** `cena_04_sala_espera_janelas_clean.jpg` | **`Fim`:** *(vazio)*
- **Tempo usado na edição:** `1.8s`.
- **Prompt Blindado:**
```text
Luxury interior architectural film. Slow, silky lateral viewpoint glide from left to right combined with a gentle pull-back, looking across the two cognac leather sofas and dark emerald armchair toward the floor-to-ceiling black-framed glass windows. Bright natural sunlight streams across the porcelain floor tiles with soft cinematic glow on the window highlights, while tree leaves outside move barely perceptibly in a light breeze. Clean unobstructed interior, strictly maintaining exact room proportions, straight window frames, and the abstract geometric painting on the sage-green left wall without distortion.
```

---

## CENA 05 — Hero Shot: Balcão da Recepção & Parede de Mármore com Logo Dourada
- **Imagem (`Início`):** `cena_05_balcao_recepcao_logo.jpg` | **`Fim`:** *(vazio)*
- **Tempo usado na edição:** `2.2s` (nos últimos 5 frames, aplique *speed-ramp* apontando para o canto direito iluminado do Espaço Kids).
- **Prompt Blindado:**
```text
Symmetrical luxury medical clinic interior shot. Slow, poised forward viewpoint push-in along the central axis toward the minimalist white reception desk and the beige travertine marble feature wall displaying the metallic gold 3D logo "neocare medicina e odontologia". Soft warm light emanates from the two circular ceiling pendants above and the warm yellow LED cove lighting of the scalloped kids' nook on the right. Subtle realistic light glint travels across the gold "neocare" letters and polished floor tiles as the perspective advances. Clean unobstructed view, strictly locking all text spelling, logo shape, laptops, trailing green plant, and architectural lines.
```

---

## CENA 06 — Espaço Kids com Iluminação Indireta Quente
- **Imagem (`Início`):** `cena_06_espaco_kids_led.jpg` | **`Fim`:** *(vazio)*
- **Tempo usado na edição:** `1.4s`.
- **Prompt Blindado:**
```text
Boutique interior detail film with soft depth of field. Smooth diagonal viewpoint glide from left to right with a gentle pull-back along the curved kids' corner shelf. Warm golden LED strip backlighting behind the rounded beige vertical wall slats casts an inviting architectural glow onto the sage-green corner wall and hanging ivy leaves above. Natural 3D parallax separates the red toy train and red toy airplane in the foreground from the children's storybooks and dental toy case behind them. Clean unobstructed frame, keeping all book covers, toys, and rounded slats sharp and faithful to the image.
```

---

## CENA 07 — Macro Sensorial: Folha Natural & Design Editorial
- **Imagem (`Início`):** `cena_07_macro_planta_revista.jpg` | **`Fim`:** *(vazio)*
- **Tempo usado na edição:** `1.2s` (corte rápido de textura na batida da música).
- **Prompt Blindado:**
```text
Intimate macro interior B-roll with shallow depth of field. Very slow, delicate rightward viewpoint shift with a smooth focus pull from the soft-focus green pothos leaf in the left foreground to the chrome wire rack holding the architecture magazine "Casa - Novo Industrial". Barely perceptible organic micro-movement in the green plant leaf as if touched by gentle indoor air, with realistic metallic highlights on the chrome wire rack. Clean unobstructed close-up, preserving exact printed magazine typography and page edges without altering text.
```

---

## CENA 08 — Perspectiva Interna 3/4: Visão do Atendimento para o Lounge
- **Imagem (`Início`):** `cena_08_angulo_interno_3x4_clean.jpg` | **`Fim`:** *(vazio)*
- **Tempo usado na edição:** `1.5s`.
- **Prompt Blindado:**
```text
Refined 3/4 interior architectural perspective. Smooth, slow leftward arcing movement behind the white reception desk, using the potted green plant and desk surface as a natural foreground parallax anchor while revealing the sun-drenched cognac leather sofa and deep emerald-green round armchairs. Warm natural sunlight beams highlight the leather texture of the armchairs and sofa, balanced by the soft warm circular ceiling pendants above. Clean unobstructed view with no people appearing, maintaining absolute structural stability across all chairs, glass frames, and ceiling spotlights.
```

---

## CENA 09 — Espaço Café & Poltronas Verde-Esmeralda
- **Imagem (`Início`):** `cena_09_espaco_cafe_clean.jpg` | **`Fim`:** *(vazio)*
- **Tempo usado na edição:** `1.6s`.
- **Prompt Blindado:**
```text
Luxury clinic hospitality area shot. Smooth, controlled viewpoint pull-back combined with a subtle pan to the right, moving gracefully from the travertine marble coffee counter, turned-off dark glass TV screen, and black espresso machine toward the three dark emerald-green armchairs, minimal geometric triangle wall artwork, and the warmly lit corridor with recessed linear LED ceiling light in the right background. Realistic soft reflections glide across the marble countertop, dark TV glass, and circular ceiling pendants. Clean unobstructed space, keeping every cabinet line, artwork edge, and chair completely rigid.
```

---

## CENA 10 (GRAN FINALE) — Fachada com Transição Dia → Noite (*Blue Hour*)
- **Imagem (`Início`):** `cena_01_fachada_dia.jpg`
- **Imagem (`Fim`):** `cena_10_fachada_noite_bluehour.jpg`
- **Tempo usado na edição:** `4.0s a 5.0s`.
- **Prompt Blindado (`Início` ↔ `Fim`):**
```text
Smooth, ultra-stable architectural time transition with a gentle micro push-in bridging the sunny daytime start frame to the blue-hour twilight end frame. Bright afternoon daylight gradually fades into a rich cobalt evening sky while the warm golden halo backlighting behind the "neocare medicina e odontologia 3568-0001" sign, the warm 3000K interior clinic ceiling lights behind the glass curtain wall, the amber entrance wall sconce, and the landscape uplights smoothly illuminate. Clean unobstructed exterior view, zero building morphing, locked typography, and gentle natural palm frond movement.
```
