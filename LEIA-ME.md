# SIG-GV — fontes orbitais, publicação e limites

> **Atualização de 02/12/2026:** o app abre com o **GOES-East**, atualizado a cada 10 min e mostrado semitransparente sobre o mapa de ruas (OpenStreetMap). A resolução do GOES é de 0,5–2 km, então ele serve só para nuvens e condições gerais. Como opção, há duas imagens reais da praia: **Satélite alta resolução (Esri)**, com meses de atraso, e **Sentinel-2** (10 m), com dias de atraso. Qualquer imagem com mais de 1 h de atraso aparece com o aviso de IMAGEM ORBITAL DESATUALIZADA. Sentinel-1, Landsat, MODIS/VIIRS e Sentinel Hub foram retirados.

## 1. Fontes orbitais avaliadas (litoral do Paraná)

| Fonte | Resolução | Revisita | Acesso no app | Chave? | Uso para correntes de retorno |
|---|---|---|---|---|---|
| Esri World Imagery (Maxar e outros) | ≈0,3–1 m | Mosaico, atualizado de forma irregular (meses a anos) | Tiles XYZ + data de aquisição pelo serviço `World_Imagery_Metadata_*` (o app consulta a versão mais recente) | Não para uso leve; produção: conta ArcGIS Location Platform (nível gratuito) | **Melhor para ver bancos e canais**, mas é antiga. Nunca serve como condição atual |
| Sentinel-2 L2A (Copernicus) | 10 m | ≈5 dias (S2A/B/C) | STAC + tiles do Microsoft Planetary Computer (busca a cena mais recente sobre a praia escolhida, com % de nuvens) | Não | **Melhor imagem recente gratuita.** Às vezes mostra plumas de sedimento e lacunas na espuma; não resolve canais estreitos |
| Sentinel-1 RTC (radar) | 10 m | ≈6–12 dias | STAC + tiles do Planetary Computer (VV) | Não | Atravessa nuvens; mostra rugosidade da superfície. Precisa de interpretação |
| Landsat 8/9 C2 L2 | 30 m | ≈8 dias | STAC + tiles do Planetary Computer | Não | Só contexto: resolução grossa demais |
| NOAA GOES-East (GOES-19) via NASA GIBS | 0,5–2 km | ≈10 min | Tiles WMTS; camada, matriz e horário mais recente lidos do WMTSCapabilities; o app recarrega a cada 10 min | Não | **Só nuvens e condições gerais** |
| NASA GIBS (MODIS / VIIRS) | 250–375 m | Diário, quase tempo real | Tiles WMTS por data | Não | Só nuvens e contexto regional do dia |
| Copernicus Data Space / Sentinel Hub | 10 m (S2) | ≈5 dias | WMS preparado no app | **Sim**: Instance ID gratuito | Alternativa oficial ao Planetary Computer |
| OpenStreetMap | — | contínua | Tiles | Não | Mapa convencional |

**Combinação escolhida:** Esri World Imagery como fundo de alta resolução, com a data lida no metadado, e Sentinel-2 L2A como a imagem recente real, com data, hora UTC e nuvens de cada cena. Sentinel-1, Landsat, GIBS e Sentinel Hub ficam como camadas alternativas.

**Nenhuma fonte gratuita entrega imagem "ao vivo".** O dado gratuito mais recente com resolução útil é o Sentinel-2, que tem de horas a dias de atraso e muitas vezes vem coberto de nuvens. Por isso o app mostra o aviso vermelho quando a imagem tem mais de 24 h.

## 2. Credenciais (somente Sentinel Hub)
1. Crie uma conta gratuita em https://dataspace.copernicus.eu
2. Abra o Sentinel Hub Dashboard (https://shapps.dataspace.copernicus.eu/dashboard/) e vá em **Configuration Utility**.
3. Use a "Simple WMS Instance" ou crie uma configuração com a camada TRUE-COLOR. Copie o **Instance ID**.
4. No SIG-GV, abra **Camadas**, cole o Instance ID e o nome da camada e toque em Salvar.

## 3. Como usar com GPS real
O navegador só libera o GPS em **HTTPS** e depois de o usuário tocar em "Permitir". O visualizador de artefatos do Claude bloqueia o GPS e os servidores de imagem. Por isso o app completo é o arquivo `index.html`, que deve ser hospedado em HTTPS:
- **Netlify Drop**: arraste a pasta `siggv` para https://app.netlify.com/drop. O link HTTPS sai na hora, sem configurar nada.
- **GitHub Pages** ou **Cloudflare Pages** também servem.

No iPhone, a bússola pede uma autorização extra (botão "Ativar bússola").

## 4. Inteligência artificial (próxima etapa)
Os pontos atuais são **DEMONSTRAÇÃO — DADO SIMULADO**. A classificação usa quatro níveis: 1) suscetibilidade histórica, 2) indício visual orbital, 3) risco estimado e 4) confirmação presencial, que só o guarda-vidas faz.

Pipeline proposto:
1. Montar o catálogo STAC das cenas novas (Sentinel-2 e Esri/aerofoto).
2. Criar uma máscara da zona de surfe.
3. Rodar um modelo de segmentação, por exemplo U-Net/YOLO-seg treinado em datasets públicos de rip currents somados a fotos anotadas pelo CBMPR, para marcar lacunas de espuma, canais e plumas.
4. Combinar com o histórico de ocorrências e resgates.
5. Gerar pontos com confiança e salvar em uma API FastAPI com PostGIS.
6. Ajustar o modelo com os registros de campo do app ("bandeira instalada" e "não confirmado").
