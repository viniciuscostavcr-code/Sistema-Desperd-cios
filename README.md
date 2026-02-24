# Sistema Desperdicios Mgraças
[index.html.html](https://github.com/user-attachments/files/25530417/index.html.html)
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="theme-color" content="#7B1E1E">
<title>🗑️ Desperdícios — M. Graças</title>
<style>
:root {
  --bg:      #FBF5EE;
  --white:   #FFFFFF;
  --brown:   #3D1C0A;
  --brown2:  #6B3A1F;
  --gold:    #C8960C;
  --gold-l:  #F5E6C0;
  --cream:   #FAF0DC;
  --red:     #7B1E1E;
  --red2:    #A93226;
  --red-l:   #FADBD8;
  --red-ll:  #FDF2F1;
  --green:   #1A5E38;
  --green-l: #D4EFDF;
  --orange:  #CA6F1E;
  --ora-l:   #FDEBD0;
  --blue:    #1A3E6B;
  --blue-l:  #D6EAF8;
  --gray:    #7F8C8D;
  --gray-l:  #F2F3F4;
  --shadow:  0 2px 16px rgba(61,28,10,.10);
  --rad:     14px;
}
* { box-sizing:border-box; margin:0; padding:0; -webkit-tap-highlight-color:transparent; }
html,body { height:100%; overflow:hidden; }
body { font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif; background:var(--bg); color:var(--brown); display:flex; flex-direction:column; }

/* ── HEADER ── */
header { background:var(--red); color:#fff; padding:14px 16px 12px; flex-shrink:0; }
.h-top  { display:flex; align-items:center; justify-content:space-between; }
.h-top h1 { font-size:1.05rem; font-weight:800; letter-spacing:-.3px; }
.h-badge { background:var(--gold); color:var(--brown); font-size:.72rem; font-weight:700; padding:3px 10px; border-radius:20px; }
.h-sub  { font-size:.7rem; opacity:.7; margin-top:2px; }
.h-meta { display:flex; gap:8px; margin-top:10px; flex-wrap:wrap; }
.h-chip { background:rgba(255,255,255,.15); font-size:.72rem; padding:4px 10px; border-radius:20px; }
.h-chip.date { background:rgba(255,255,255,.25); font-weight:600; }

/* ── TABS ── */
.tabs { display:flex; background:var(--red2); flex-shrink:0; }
.tab  { flex:1; text-align:center; padding:10px 4px; font-size:.75rem; font-weight:700; color:rgba(255,255,255,.6); cursor:pointer; border-bottom:3px solid transparent; transition:.15s; }
.tab.on { color:#fff; border-bottom-color:var(--gold); }

/* ── CONTENT AREA (scrollable) ── */
.content { flex:1; overflow-y:auto; -webkit-overflow-scrolling:touch; padding:12px 12px 100px; }
.view { display:none; } .view.on { display:block; }

/* ── CONTROLS ── */
.card { background:var(--white); border-radius:var(--rad); padding:14px; box-shadow:var(--shadow); margin-bottom:12px; }
.row2 { display:grid; grid-template-columns:1fr 1fr; gap:10px; }
label { font-size:.65rem; font-weight:700; text-transform:uppercase; letter-spacing:.8px; color:var(--brown2); display:block; margin-bottom:4px; }
select,input[type=date] {
  width:100%; border:2px solid var(--gold-l); border-radius:9px;
  padding:9px 11px; font-size:.9rem; color:var(--brown); background:var(--cream);
  outline:none; appearance:none; -webkit-appearance:none; font-family:inherit;
}
select:focus,input:focus { border-color:var(--gold); background:#fff; }

/* ── SETOR PILLS ── */
.setores { display:flex; gap:7px; margin-bottom:12px; }
.spill {
  flex:1; text-align:center; padding:9px 6px; border-radius:10px;
  font-size:.75rem; font-weight:700; border:2px solid var(--gold-l);
  background:var(--white); color:var(--gray); cursor:pointer; transition:.15s;
}
.spill.on { color:#fff; border-color:transparent; }
.spill[data-s="PADARIA"].on    { background:var(--blue); }
.spill[data-s="CONFEITARIA"].on{ background:var(--red2); }
.spill[data-s="LANCHONETE"].on { background:var(--green); }
.spill[data-s="TODOS"].on      { background:var(--brown); }

/* ── SEARCH ── */
.srch-wrap { position:relative; margin-bottom:10px; }
.srch-wrap input {
  width:100%; border:2px solid var(--gold-l); border-radius:10px;
  padding:10px 12px 10px 38px; font-size:.9rem; color:var(--brown);
  background:var(--white); box-shadow:var(--shadow); outline:none; font-family:inherit;
}
.srch-wrap input:focus { border-color:var(--gold); }
.srch-ico { position:absolute; left:11px; top:50%; transform:translateY(-50%); font-size:1rem; opacity:.45; }

/* ── SECTION HEADER ── */
.sec-hdr {
  font-size:.65rem; font-weight:700; text-transform:uppercase; letter-spacing:1px;
  color:var(--gray); padding:4px 2px; margin-bottom:6px; margin-top:4px;
  display:flex; justify-content:space-between;
}

/* ── PRODUCT CARD ── */
.plist { display:flex; flex-direction:column; gap:7px; }
.pcard {
  background:var(--white); border-radius:12px; padding:11px 12px;
  display:flex; align-items:center; gap:10px;
  box-shadow:0 1px 8px rgba(61,28,10,.06);
  border-left:4px solid var(--gold-l); transition:all .15s;
  position:relative;
}
.pcard.filled { border-left-color:var(--red2); }
.pcard[data-setor="PADARIA"]     { }
.pcard[data-setor="PADARIA"].filled    { border-left-color:var(--blue); }
.pcard[data-setor="CONFEITARIA"].filled{ border-left-color:var(--red2); }
.pcard[data-setor="LANCHONETE"].filled { border-left-color:var(--green); }

.p-ico  { font-size:1.35rem; width:34px; text-align:center; flex-shrink:0; }
.p-info { flex:1; min-width:0; }
.p-name { font-weight:600; font-size:.84rem; white-space:nowrap; overflow:hidden; text-overflow:ellipsis; }
.p-meta { font-size:.65rem; color:var(--gray); margin-top:1px; }
.setor-tag {
  font-size:.6rem; font-weight:700; padding:2px 6px; border-radius:6px;
  display:inline-block; margin-top:2px;
}
.setor-tag.PADARIA     { background:var(--blue-l);  color:var(--blue);  }
.setor-tag.CONFEITARIA { background:var(--red-l);   color:var(--red);   }
.setor-tag.LANCHONETE  { background:var(--green-l); color:var(--green); }

.p-qty { display:flex; align-items:center; gap:5px; flex-shrink:0; }
.qbtn {
  width:28px; height:28px; border-radius:7px; border:2px solid var(--red-l);
  background:var(--red-ll); font-size:.95rem; font-weight:700; color:var(--red2);
  cursor:pointer; display:flex; align-items:center; justify-content:center; transition:.1s;
}
.qbtn:active { background:var(--red-l); transform:scale(.9); }
.qinp {
  width:58px; text-align:center; border:2px solid var(--gold-l); border-radius:7px;
  padding:4px 2px; font-size:.92rem; font-weight:700; color:var(--brown);
  background:var(--cream); outline:none; font-family:inherit;
}
.qinp:focus { border-color:var(--gold); background:#fff; }
.qinp.v    { background:var(--red-ll); border-color:var(--red2); color:var(--red2); }

/* ── EMPTY ── */
.empty { text-align:center; padding:40px 20px; color:var(--gray); }
.empty .big { font-size:2.2rem; margin-bottom:8px; }
.empty p { font-size:.85rem; }

/* ── BOTTOM BAR ── */
.bar {
  position:fixed; bottom:0; left:0; right:0;
  background:var(--white); border-top:2px solid var(--red-l);
  padding:11px 14px; display:flex; gap:9px; align-items:center;
  box-shadow:0 -4px 20px rgba(61,28,10,.12); z-index:100;
}
.bar-txt { flex:1; }
.bar-txt strong { font-size:.95rem; font-weight:700; display:block; }
.bar-txt span   { font-size:.72rem; color:var(--gray); }
.bsave {
  background:var(--red); color:#fff; border:none; border-radius:11px;
  padding:12px 20px; font-size:.88rem; font-weight:700; cursor:pointer; transition:.15s;
}
.bsave:active   { transform:scale(.97); }
.bsave:disabled { opacity:.35; cursor:not-allowed; }
.bview {
  background:var(--gold); color:var(--brown); border:none; border-radius:11px;
  padding:12px 14px; font-size:.82rem; font-weight:700; cursor:pointer;
}

/* ── TOAST ── */
.toast {
  position:fixed; top:75px; left:50%; transform:translateX(-50%) translateY(-16px);
  background:var(--brown); color:#fff; padding:10px 20px; border-radius:24px;
  font-size:.84rem; font-weight:600; opacity:0; pointer-events:none;
  transition:.28s; z-index:999; white-space:nowrap; box-shadow:var(--shadow);
}
.toast.on { opacity:1; transform:translateX(-50%) translateY(0); }
.toast.ok  { background:var(--green); }
.toast.err { background:var(--red2); }

/* ── MODAL ── */
.overlay { display:none; position:fixed; inset:0; background:rgba(0,0,0,.45); z-index:200; align-items:flex-end; }
.overlay.on { display:flex; }
.modal {
  background:var(--white); border-radius:20px 20px 0 0; width:100%;
  max-height:82vh; overflow-y:auto; padding:20px 16px 36px;
  animation:up .25s ease;
}
@keyframes up { from{transform:translateY(36px);opacity:0} to{transform:translateY(0);opacity:1} }
.m-handle { width:36px;height:4px;background:var(--red-l);border-radius:2px;margin:0 auto 18px; }
.m-title  { font-size:1rem; font-weight:800; margin-bottom:14px; }
.m-item   { display:flex; align-items:center; justify-content:space-between; padding:9px 0; border-bottom:1px solid var(--gold-l); font-size:.84rem; gap:8px; }
.m-item:last-child { border:none; }
.m-name { font-weight:600; flex:1; }
.m-tag  { font-size:.6rem; font-weight:700; padding:2px 6px; border-radius:5px; flex-shrink:0; }
.m-qty  { font-weight:700; color:var(--red2); font-size:.95rem; min-width:40px; text-align:right; }
.m-del  { background:none;border:none;cursor:pointer;font-size:1rem;color:var(--red2);padding:2px 6px;border-radius:6px; }
.m-del:hover { background:var(--red-l); }
.m-btns { display:flex; gap:9px; margin-top:18px; }
.m-btn  { flex:1; border:none; border-radius:11px; padding:13px; font-size:.88rem; font-weight:700; cursor:pointer; font-family:inherit; }
.m-btn.gold  { background:var(--gold); color:var(--brown); }
.m-btn.gray  { background:var(--gray-l); color:var(--brown); }

/* ── HISTÓRICO ── */
.h-day { background:var(--cream); border-radius:11px; padding:13px; margin-bottom:10px; }
.h-day-top { display:flex; justify-content:space-between; align-items:center; margin-bottom:8px; }
.h-day-top strong { font-size:.85rem; font-weight:700; }
.h-day-top span   { font-size:.7rem; color:var(--gray); }
.h-reg  { display:flex; justify-content:space-between; align-items:center; padding:5px 0; border-bottom:1px solid var(--gold-l); font-size:.8rem; gap:6px; }
.h-reg:last-child { border:none; }
.h-reg-name { flex:1; font-weight:500; }
.h-reg-qty  { font-weight:700; color:var(--red2); }
.h-exp  { width:100%; background:var(--gold); color:var(--brown); border:none; border-radius:10px; padding:12px; font-size:.88rem; font-weight:700; cursor:pointer; margin-bottom:10px; font-family:inherit; }
.h-clr  { width:100%; background:var(--red-l); color:var(--red2); border:none; border-radius:10px; padding:10px; font-size:.82rem; font-weight:700; cursor:pointer; margin-top:4px; font-family:inherit; }

/* ── RESUMO ── */
.resumo-block { background:var(--white); border-radius:12px; padding:14px; box-shadow:var(--shadow); margin-bottom:10px; }
.resumo-block h3 { font-size:.78rem; font-weight:700; text-transform:uppercase; letter-spacing:.8px; color:var(--gray); margin-bottom:10px; }
.resumo-row { display:flex; justify-content:space-between; align-items:center; padding:6px 0; border-bottom:1px solid var(--gold-l); font-size:.83rem; }
.resumo-row:last-child { border:none; }
.resumo-row .rqty { font-weight:700; font-size:.9rem; }
.resumo-row.PADARIA .rqty    { color:var(--blue); }
.resumo-row.CONFEITARIA .rqty{ color:var(--red2); }
.resumo-row.LANCHONETE .rqty { color:var(--green); }

@media (min-width:520px) { .content { max-width:520px; margin:0 auto; } .bar { max-width:520px; left:50%; transform:translateX(-50%); } }
</style>
</head>
<body>

<header>
  <div class="h-top">
    <div>
      <h1>🗑️ Controle de Desperdícios</h1>
      <div class="h-sub">Mercadinho M. Graças</div>
    </div>
    <span class="h-badge" id="hBadge">0 itens</span>
  </div>
  <div class="h-meta">
    <span class="h-chip date" id="hDate">—</span>
    <span class="h-chip" id="hSetor">Todos os setores</span>
  </div>
</header>

<div class="tabs">
  <div class="tab on"  onclick="go('reg')">📝 Registrar</div>
  <div class="tab"     onclick="go('hist')">📋 Histórico</div>
  <div class="tab"     onclick="go('res')">📊 Resumo</div>
</div>

<div class="content">

  <!-- ══ REGISTRAR ══ -->
  <div class="view on" id="v-reg">
    <div class="card">
      <div class="row2">
        <div><label>📅 Data</label><input type="date" id="iData" oninput="syncHeader()"></div>
        <div><label>👤 Responsável</label>
          <select id="iResp">
            <option>JOÃO</option><option>MARIA</option><option>PEDRO</option><option>ANA</option><option>OUTRO</option>
          </select>
        </div>
      </div>
      <div style="margin-top:10px">
        <label>📝 Motivo</label>
        <select id="iMotivo">
          <option value="VENCIDO">🕐 Produto Vencido</option>
          <option value="SOBRA">🍽️ Sobra do Dia</option>
          <option value="QUEIMADO">🔥 Queimado no Forno</option>
          <option value="DANIFICADO">💥 Danificado</option>
          <option value="QUEDA">📦 Queda / Acidente</option>
          <option value="OUTRO">❓ Outro</option>
        </select>
      </div>
    </div>

    <!-- Filtro por setor -->
    <div class="setores">
      <div class="spill on" data-s="TODOS"      onclick="setSetor('TODOS')">🏪 Todos</div>
      <div class="spill"    data-s="PADARIA"    onclick="setSetor('PADARIA')">🍞 Padaria</div>
      <div class="spill"    data-s="CONFEITARIA"onclick="setSetor('CONFEITARIA')">🎂 Confeit.</div>
      <div class="spill"    data-s="LANCHONETE" onclick="setSetor('LANCHONETE')">🥟 Lanch.</div>
    </div>

    <div class="srch-wrap">
      <span class="srch-ico">🔍</span>
      <input type="text" id="iSearch" placeholder="Buscar produto..." oninput="render()">
    </div>

    <div class="sec-hdr">
      <span id="listLabel">Produtos</span>
      <span id="listCount" style="color:var(--brown)"></span>
    </div>
    <div class="plist" id="pList"></div>
  </div>

  <!-- ══ HISTÓRICO ══ -->
  <div class="view" id="v-hist">
    <div id="histContent"></div>
  </div>

  <!-- ══ RESUMO ══ -->
  <div class="view" id="v-res">
    <div id="resContent"></div>
  </div>

</div><!-- /content -->

<div class="bar">
  <div class="bar-txt">
    <strong id="barCount">0 produtos</strong>
    <span id="barSub">Nenhum registrado</span>
  </div>
  <button class="bview" onclick="openModal()">Ver tudo</button>
  <button class="bsave" id="bSave" onclick="salvar()" disabled>💾 Salvar</button>
</div>

<div class="toast" id="toast"></div>

<div class="overlay" id="overlay" onclick="closeModal(event)">
  <div class="modal">
    <div class="m-handle"></div>
    <div class="m-title" id="mTitle">Desperdícios do dia</div>
    <div id="mContent"></div>
    <div class="m-btns">
      <button class="m-btn gold" onclick="exportCSV()">⬇️ Exportar CSV</button>
      <button class="m-btn gray" onclick="closeModal()">Fechar</button>
    </div>
  </div>
</div>

<script>
// ════════════════════════════════
// DADOS — 143 PRODUTOS COM SETOR
// ════════════════════════════════
const PRODS = [
  // PADARIA (45)
  {cod:'6953',nome:'PÃO 12 GRÃOS LIGHT KG',       setor:'PADARIA'},
  {cod:'5366',nome:'PÃO DA FAZENDA KG',             setor:'PADARIA'},
  {cod:'3657',nome:'PÃO DE CAIXA INTEGRAL LIGHT',  setor:'PADARIA'},
  {cod:'1710',nome:'PÃO DE BATATA KG',              setor:'PADARIA'},
  {cod:'1034',nome:'PÃO ITALIANO',                  setor:'PADARIA'},
  {cod:'6952',nome:'PÃO CENTEIO LIGHT KG',          setor:'PADARIA'},
  {cod:'6636',nome:'BISCOITO AMANTEIGADO KG',       setor:'PADARIA'},
  {cod:'4299',nome:'BISCOITO POLVILHO KG',          setor:'PADARIA'},
  {cod:'7460',nome:'BOLACHA 7 CAPAS KG',            setor:'PADARIA'},
  {cod:'4355',nome:'BOLACHA DE ALHO',               setor:'PADARIA'},
  {cod:'4346',nome:'BOLACHA DE CEBOLA',             setor:'PADARIA'},
  {cod:'526', nome:'BOLACHA DE COCO',               setor:'PADARIA'},
  {cod:'9652',nome:'BOLACHA INT DA CASA KG',        setor:'PADARIA'},
  {cod:'5656',nome:'BOLACHA MARAGOGI KG',           setor:'PADARIA'},
  {cod:'5264',nome:'BOLACHA PORTUGUESA KG',         setor:'PADARIA'},
  {cod:'1545',nome:'BOLACHA PRAEIRA DA CASA KG',    setor:'PADARIA'},
  {cod:'1546',nome:'BOLACHA SODA DA CASA KG',       setor:'PADARIA'},
  {cod:'858', nome:'BOLACHA SUIÇA DA CASA KG',      setor:'PADARIA'},
  {cod:'7949',nome:'COOKIES CHOC / LARANJA',        setor:'PADARIA'},
  {cod:'5246',nome:'CROASSAINT',                    setor:'PADARIA'},
  {cod:'3536',nome:'CROISSANTE SANDUICHE',          setor:'PADARIA'},
  {cod:'1556',nome:'PANETONE DA CASA KG',           setor:'PADARIA'},
  {cod:'4242',nome:'PANETONE DE CHOCOLATE KG',      setor:'PADARIA'},
  {cod:'6713',nome:'PÃO AÇAI C/GUARANA',            setor:'PADARIA'},
  {cod:'4206',nome:'PÃO AUTRALIANO KG',             setor:'PADARIA'},
  {cod:'4576',nome:'PÃO BOLACHÃO KG',               setor:'PADARIA'},
  {cod:'5529',nome:'PÃO BRIOCHE KG',                setor:'PADARIA'},
  {cod:'1543',nome:'PÃO CACHORRO QUENTE KG',        setor:'PADARIA'},
  {cod:'5829',nome:'PÃO DE ALHO KG',               setor:'PADARIA'},
  {cod:'6955',nome:'PÃO DE CAIXA CENTEIO LIGHT KG',setor:'PADARIA'},
  {cod:'1542',nome:'PÃO DE CAIXA KG',              setor:'PADARIA'},
  {cod:'6954',nome:'PÃO DE CAIXA MULTIGRÃOS KG',   setor:'PADARIA'},
  {cod:'8662',nome:'PÃO DE CHIA KG',               setor:'PADARIA'},
  {cod:'1544',nome:'PÃO DE HAMBURGUER KG',          setor:'PADARIA'},
  {cod:'714', nome:'PÃO DOCE KG',                   setor:'PADARIA'},
  {cod:'715', nome:'PÃO FRANCES INT KG',            setor:'PADARIA'},
  {cod:'708', nome:'PÃO FRANCES KG',               setor:'PADARIA'},
  {cod:'9542',nome:'PÃO MINI DOG KG',              setor:'PADARIA'},
  {cod:'4098',nome:'PÃO PIZZA FATIA',              setor:'PADARIA'},
  {cod:'2540',nome:'PÃO QUINOA',                   setor:'PADARIA'},
  {cod:'9666',nome:'PÃO RECIFE KG',                setor:'PADARIA'},
  {cod:'6276',nome:'ROSQUINHAS',                   setor:'PADARIA'},
  {cod:'9636',nome:'TARECO',                        setor:'PADARIA'},
  {cod:'1557',nome:'TORRADA DA CASA KG',           setor:'PADARIA'},
  {cod:'1566',nome:'TORRADA DE ALHO',              setor:'PADARIA'},
  // CONFEITARIA (70)
  {cod:'5362',nome:'BOLO DE BANANA',               setor:'CONFEITARIA'},
  {cod:'5221',nome:'BOLO DE PAMONHA',              setor:'CONFEITARIA'},
  {cod:'5421',nome:'BRIGADEIRÃO',                  setor:'CONFEITARIA'},
  {cod:'5368',nome:'BOLO DE AMEIXA',               setor:'CONFEITARIA'},
  {cod:'2657',nome:'BOLO DE MACAXEIRA',            setor:'CONFEITARIA'},
  {cod:'9599',nome:'BOLO DE MILHO',                setor:'CONFEITARIA'},
  {cod:'',    nome:'BOLO DE NOIVA',                setor:'CONFEITARIA'},
  {cod:'5364',nome:'BOLO DE COCADA',               setor:'CONFEITARIA'},
  {cod:'1574',nome:'DONUTS',                        setor:'CONFEITARIA'},
  {cod:'9526',nome:'BOLO MESCLADO',                setor:'CONFEITARIA'},
  {cod:'9525',nome:'BOLO DE TRIGO',                setor:'CONFEITARIA'},
  {cod:'2658',nome:'BOLO DE MANDIOCA',             setor:'CONFEITARIA'},
  {cod:'3634',nome:'BOLO SURPRESA DE AMEIXA',      setor:'CONFEITARIA'},
  {cod:'5697',nome:'BOLO ENGORDA MARIDO',          setor:'CONFEITARIA'},
  {cod:'5363',nome:'BOLO DE ABACAXI',              setor:'CONFEITARIA'},
  {cod:'5452',nome:'PUDIM',                         setor:'CONFEITARIA'},
  {cod:'5458',nome:'TORTA DOCE DE LEITE KG',       setor:'CONFEITARIA'},
  {cod:'3592',nome:'BANOFFE UND',                  setor:'CONFEITARIA'},
  {cod:'6655',nome:'BISCOITO CHAMPANHE',           setor:'CONFEITARIA'},
  {cod:'1756',nome:'BOLO BACIA',                   setor:'CONFEITARIA'},
  {cod:'1666',nome:'BOLO BEM BOCADO MACAX',        setor:'CONFEITARIA'},
  {cod:'9527',nome:'BOLO DE AIMPIM',               setor:'CONFEITARIA'},
  {cod:'9648',nome:'BOLO DE BANANA C/CANELA',      setor:'CONFEITARIA'},
  {cod:'5367',nome:'BOLO DE CANJICA',              setor:'CONFEITARIA'},
  {cod:'5360',nome:'BOLO DE CENOURA',              setor:'CONFEITARIA'},
  {cod:'2147',nome:'BOLO DE CHURROS',              setor:'CONFEITARIA'},
  {cod:'9296',nome:'BOLO DE COCO',                 setor:'CONFEITARIA'},
  {cod:'9643',nome:'BOLO DE FRUTAS VERMELHAS',     setor:'CONFEITARIA'},
  {cod:'9531',nome:'BOLO DE LARANJA',              setor:'CONFEITARIA'},
  {cod:'4273',nome:'BOLO DE LEITE CONDENSADO',     setor:'CONFEITARIA'},
  {cod:'4529',nome:'BOLO DE LIMÃO',                setor:'CONFEITARIA'},
  {cod:'6696',nome:'BOLO DE MAÇA',                 setor:'CONFEITARIA'},
  {cod:'6612',nome:'BOLO DE MAÇA C/ CANELA',       setor:'CONFEITARIA'},
  {cod:'9534',nome:'BOLO DE MARACUJA',             setor:'CONFEITARIA'},
  {cod:'6746',nome:'BOLO DE MILHO CREMOSO',        setor:'CONFEITARIA'},
  {cod:'5986',nome:'BOLO DE MILHO VERDE',          setor:'CONFEITARIA'},
  {cod:'6164',nome:'BOLO DE NAPOLITANO',           setor:'CONFEITARIA'},
  {cod:'6676',nome:'BOLO DE PAÇOCA',               setor:'CONFEITARIA'},
  {cod:'2652',nome:'BOLO DE PÉ DE MOLEQUE',        setor:'CONFEITARIA'},
  {cod:'5518',nome:'BOLO DE POTE DE CHOCOLATE',    setor:'CONFEITARIA'},
  {cod:'5029',nome:'BOLO DE PRESTIGIO',            setor:'CONFEITARIA'},
  {cod:'6413',nome:'BOLO DE QUEIJO',               setor:'CONFEITARIA'},
  {cod:'6988',nome:'BOLO DE TAPIO C/LEITE CONDE',  setor:'CONFEITARIA'},
  {cod:'5640',nome:'BOLO DE TAPIOCA',              setor:'CONFEITARIA'},
  {cod:'9521',nome:'BOLO FORMIGUEIRO',             setor:'CONFEITARIA'},
  {cod:'6764',nome:'BOLO GIENECCHINE',             setor:'CONFEITARIA'},
  {cod:'6394',nome:'BOLO INGLES',                  setor:'CONFEITARIA'},
  {cod:'2457',nome:'BOLO PUDIM KG',                setor:'CONFEITARIA'},
  {cod:'6761',nome:'BOLO PUDIM UND',               setor:'CONFEITARIA'},
  {cod:'4477',nome:'BOLO SOUZA LEÃO',              setor:'CONFEITARIA'},
  {cod:'6371',nome:'BOLO SURPRESA AMENDOIM',       setor:'CONFEITARIA'},
  {cod:'6723',nome:'BOLO SURPRESA CASTANHA',       setor:'CONFEITARIA'},
  {cod:'6544',nome:'BOLO SURPRESA DE COCO',        setor:'CONFEITARIA'},
  {cod:'6449',nome:'BOLO SURPRESA NATAGOIABA',     setor:'CONFEITARIA'},
  {cod:'1593',nome:'BOLO XADREZ',                  setor:'CONFEITARIA'},
  {cod:'1547',nome:'BROA',                          setor:'CONFEITARIA'},
  {cod:'6792',nome:'COCADA',                        setor:'CONFEITARIA'},
  {cod:'4599',nome:'DELICIA DE ABACAXI UND',       setor:'CONFEITARIA'},
  {cod:'6762',nome:'DOCE DE BANANA',               setor:'CONFEITARIA'},
  {cod:'6026',nome:'MINI BROA',                    setor:'CONFEITARIA'},
  {cod:'5455',nome:'MOUSSES',                       setor:'CONFEITARIA'},
  {cod:'6040',nome:'PALHA ITALIANA',               setor:'CONFEITARIA'},
  {cod:'5865',nome:'PALMIER',                       setor:'CONFEITARIA'},
  {cod:'5065',nome:'PÃO DE MEL',                   setor:'CONFEITARIA'},
  {cod:'7626',nome:'QUEIJADINHA',                  setor:'CONFEITARIA'},
  {cod:'1595',nome:'TORTA CHOCOLATE KG',           setor:'CONFEITARIA'},
  {cod:'5459',nome:'TORTA LIMÃO KG',               setor:'CONFEITARIA'},
  {cod:'6765',nome:'TORTA MARACUJA KG',            setor:'CONFEITARIA'},
  {cod:'6861',nome:'TORTA MORANGO KG',             setor:'CONFEITARIA'},
  {cod:'5982',nome:'TORTAS ESPECIAL KG',           setor:'CONFEITARIA'},
  // LANCHONETE (28)
  {cod:'9452',nome:'MINI COXINHA DE FRANGO',       setor:'LANCHONETE'},
  {cod:'5051',nome:'FOLHADOS',                      setor:'LANCHONETE'},
  {cod:'',    nome:'BOLINHO DE BACALHAU',           setor:'LANCHONETE'},
  {cod:'9774',nome:'CAMARÃO EMPANADO',             setor:'LANCHONETE'},
  {cod:'4773',nome:'MINI CHURROS',                 setor:'LANCHONETE'},
  {cod:'6759',nome:'BOLINHO DE QUEIJO',            setor:'LANCHONETE'},
  {cod:'5331',nome:'MINI COXINHA DE FRAG C/ REQ',  setor:'LANCHONETE'},
  {cod:'6582',nome:'MINI COXINHA DE CHARQUE',      setor:'LANCHONETE'},
  {cod:'6849',nome:'BOLINHO DE QJO C/ CALABR',     setor:'LANCHONETE'},
  {cod:'6540',nome:'CANJICA',                       setor:'LANCHONETE'},
  {cod:'9453',nome:'COXINHA',                       setor:'LANCHONETE'},
  {cod:'5705',nome:'EMPADA UND',                   setor:'LANCHONETE'},
  {cod:'9455',nome:'ENROLADINHO',                  setor:'LANCHONETE'},
  {cod:'4203',nome:'MINI CROASSANT KG',            setor:'LANCHONETE'},
  {cod:'4370',nome:'MINI CROiSSANT DOCE KG',       setor:'LANCHONETE'},
  {cod:'9681',nome:'MINI EMPADA KG',               setor:'LANCHONETE'},
  {cod:'7561',nome:'MINI FRANCES KG',              setor:'LANCHONETE'},
  {cod:'715', nome:'MINI INTEGRAL DA CASA KG',     setor:'LANCHONETE'},
  {cod:'7846',nome:'MINI PIZZA UNIDADE',           setor:'LANCHONETE'},
  {cod:'4451',nome:'PÃO DE QUEIJO KG',             setor:'LANCHONETE'},
  {cod:'5129',nome:'PASTEL DE CARNE',              setor:'LANCHONETE'},
  {cod:'9439',nome:'QUICHE DE ALHO PORO',          setor:'LANCHONETE'},
  {cod:'6330',nome:'SALG DE BATATA/FGO UND',       setor:'LANCHONETE'},
  {cod:'633', nome:'SALGADO DE BATAT CALABRESA',   setor:'LANCHONETE'},
  {cod:'6631',nome:'SALGADO DE BATAT MISTO UND',   setor:'LANCHONETE'},
  {cod:'6331',nome:'SALGADO DE BATATA MISTO',      setor:'LANCHONETE'},
  {cod:'7485',nome:'SONHO DA CASA KG',             setor:'LANCHONETE'},
  {cod:'6957',nome:'TORTA SALGADA KG',             setor:'LANCHONETE'},
];

const ICO = {PADARIA:'🍞', CONFEITARIA:'🎂', LANCHONETE:'🥟'};
const DIAS = ['Domingo','Segunda-feira','Terça-feira','Quarta-feira','Quinta-feira','Sexta-feira','Sábado'];
const key = p => `${p.setor}|${p.cod}|${p.nome}`;

// ── ESTADO ──
let qty   = {};
let setor = 'TODOS';
let hist  = JSON.parse(localStorage.getItem('mg_desp') || '[]');

// ── INIT ──
(function(){
  const t = new Date(), y=t.getFullYear(), m=String(t.getMonth()+1).padStart(2,'0'), d=String(t.getDate()).padStart(2,'0');
  document.getElementById('iData').value=`${y}-${m}-${d}`;
  syncHeader(); render();
})();

function syncHeader(){
  const v = document.getElementById('iData').value;
  if(!v) return;
  const dt = new Date(v+'T12:00:00');
  document.getElementById('hDate').textContent = dt.toLocaleDateString('pt-BR')+' — '+DIAS[dt.getDay()];
}

// ── TABS ──
function go(tab){
  document.querySelectorAll('.tab').forEach((t,i)=> t.classList.toggle('on', ['reg','hist','res'][i]===tab));
  document.querySelectorAll('.view').forEach(v=> v.classList.remove('on'));
  document.getElementById('v-'+tab).classList.add('on');
  if(tab==='hist') renderHist();
  if(tab==='res')  renderRes();
}

// ── SETOR FILTER ──
function setSetor(s){
  setor=s;
  document.querySelectorAll('.spill').forEach(el=> el.classList.toggle('on', el.dataset.s===s));
  document.getElementById('hSetor').textContent = s==='TODOS' ? 'Todos os setores' : s;
  render();
}

// ── RENDER LIST ──
function render(){
  const q = document.getElementById('iSearch').value.toLowerCase().trim();
  let list = PRODS;
  if(setor!=='TODOS') list = list.filter(p=>p.setor===setor);
  if(q) list = list.filter(p=>p.nome.toLowerCase().includes(q));

  document.getElementById('listLabel').textContent = setor==='TODOS' ? 'Todos os produtos' : setor;
  document.getElementById('listCount').textContent = list.length + ' produtos';

  if(!list.length){
    document.getElementById('pList').innerHTML=`<div class="empty"><div class="big">🔍</div><p>Nenhum produto encontrado</p></div>`;
    return;
  }

  document.getElementById('pList').innerHTML = list.map(p=>{
    const k=key(p), v=qty[k]||'', filled=v>0;
    const safeId = k.replace(/[^a-z0-9]/gi,'_');
    return `<div class="pcard ${filled?'filled':''}" data-setor="${p.setor}" id="c${safeId}">
      <span class="p-ico">${ICO[p.setor]||'📦'}</span>
      <div class="p-info">
        <div class="p-name">${p.nome}</div>
        <div class="p-meta">COD: ${p.cod||'—'}</div>
        <span class="setor-tag ${p.setor}">${p.setor}</span>
      </div>
      <div class="p-qty">
        <button class="qbtn" onclick="adj('${k}',-1,event)">−</button>
        <input class="qinp ${v?'v':''}" type="number" min="0" step="0.1"
          value="${v}" placeholder="0" id="q${safeId}"
          oninput="chg('${k}',this)" onfocus="this.select()">
        <button class="qbtn" onclick="adj('${k}',1,event)">+</button>
      </div>
    </div>`;
  }).join('');
  upBar();
}

function chg(k,el){
  const v=parseFloat(el.value);
  if(!isNaN(v)&&v>0){qty[k]=v;el.classList.add('v');}
  else{delete qty[k];el.classList.remove('v');}
  const safeId=k.replace(/[^a-z0-9]/gi,'_');
  const card=document.getElementById('c'+safeId);
  if(card) card.classList.toggle('filled',!!qty[k]);
  upBar();
}

function adj(k,d,evt){
  evt.stopPropagation();
  const safeId=k.replace(/[^a-z0-9]/gi,'_');
  const el=document.getElementById('q'+safeId);
  const cur=parseFloat(el.value)||0;
  const nv=Math.max(0,parseFloat((cur+d*0.5).toFixed(1)));
  el.value=nv>0?nv:'';
  chg(k,el);
}

function upBar(){
  const n=Object.keys(qty).length;
  document.getElementById('hBadge').textContent=n+' ite'+(n===1?'m':'ns');
  document.getElementById('barCount').textContent=n+' produto'+(n!==1?'s':'');
  document.getElementById('barSub').textContent=n===0?'Nenhum registrado':'Prontos para salvar';
  document.getElementById('bSave').disabled=n===0;
}

// ── SALVAR ──
function salvar(){
  const data=document.getElementById('iData').value;
  const resp=document.getElementById('iResp').value;
  const motivo=document.getElementById('iMotivo').value;
  if(!data){toast('⚠️ Selecione a data!','err');return;}
  const n=Object.keys(qty).length;
  if(!n){toast('⚠️ Nenhuma quantidade!','err');return;}

  const dt=new Date(data+'T12:00:00');
  const dataFmt=dt.toLocaleDateString('pt-BR');
  const diaSem=DIAS[dt.getDay()];

  const regs=Object.entries(qty).map(([k,v])=>{
    const p=PRODS.find(x=>key(x)===k)||{nome:k,cod:'',setor:'?'};
    return{produto:p.nome,cod:p.cod,setor:p.setor,qty:v,motivo,resp,data:dataFmt,diaSem};
  });

  // Agrupa por data+motivo
  const idx=hist.findIndex(h=>h.data===dataFmt&&h.motivo===motivo&&h.resp===resp);
  if(idx>=0) hist[idx].regs=[...hist[idx].regs,...regs];
  else hist.unshift({data:dataFmt,diaSem,resp,motivo,regs});
  localStorage.setItem('mg_desp',JSON.stringify(hist));

  toast(`✅ ${n} itens salvos!`,'ok');
  qty={}; render(); renderHist();
}

// ── MODAL ──
function openModal(){
  const n=Object.keys(qty).length;
  if(!n){toast('Nenhum item registrado');return;}
  const data=document.getElementById('iData').value;
  const resp=document.getElementById('iResp').value;
  const dt=new Date(data+'T12:00:00');
  document.getElementById('mTitle').textContent=`🗑️ ${dt.toLocaleDateString('pt-BR')} — ${resp}`;

  document.getElementById('mContent').innerHTML=Object.entries(qty).map(([k,v])=>{
    const p=PRODS.find(x=>key(x)===k)||{nome:k,setor:'?'};
    return`<div class="m-item">
      <span class="m-name">${p.nome}</span>
      <span class="m-tag ${p.setor}">${p.setor}</span>
      <span class="m-qty">${v}</span>
      <button class="m-del" onclick="rem('${k}')">🗑</button>
    </div>`;
  }).join('');
  document.getElementById('overlay').classList.add('on');
}
function rem(k){delete qty[k];upBar();openModal();render();}
function closeModal(e){if(!e||e.target===document.getElementById('overlay')) document.getElementById('overlay').classList.remove('on');}

// ── EXPORT CSV ──
function exportCSV(){
  const data=document.getElementById('iData').value;
  const resp=document.getElementById('iResp').value;
  const motivo=document.getElementById('iMotivo').value;
  const dt=new Date(data+'T12:00:00');
  const dataFmt=dt.toLocaleDateString('pt-BR');
  const diaSem=DIAS[dt.getDay()];

  let csv='PRODUTO;COD;SETOR;QUANTIDADE;MOTIVO;DATA;DIA SEMANA;RESPONSAVEL\n';
  Object.entries(qty).forEach(([k,v])=>{
    const p=PRODS.find(x=>key(x)===k)||{nome:k,cod:'',setor:'?'};
    csv+=`${p.nome};${p.cod};${p.setor};${v};${motivo};${dataFmt};${diaSem};${resp}\n`;
  });
  dl(csv,`desperdicios_${data}.csv`);
  toast('📥 CSV exportado!','ok');
}

function exportTodoCsv(){
  let csv='PRODUTO;COD;SETOR;QUANTIDADE;MOTIVO;DATA;DIA SEMANA;RESPONSAVEL\n';
  hist.forEach(h=>h.regs.forEach(r=>{
    csv+=`${r.produto};${r.cod};${r.setor};${r.qty};${r.motivo};${r.data};${r.diaSem};${r.resp}\n`;
  }));
  dl(csv,'historico_desperdicios.csv');
  toast('📥 Histórico exportado!','ok');
}

function dl(content,filename){
  const b=new Blob(['\ufeff'+content],{type:'text/csv;charset=utf-8'});
  const u=URL.createObjectURL(b),a=document.createElement('a');
  a.href=u;a.download=filename;a.click();URL.revokeObjectURL(u);
}

// ── HISTÓRICO ──
function renderHist(){
  const el=document.getElementById('histContent');
  if(!hist.length){
    el.innerHTML=`<div class="empty"><div class="big">📋</div><p>Nenhum registro salvo ainda.</p></div>`;
    return;
  }
  el.innerHTML=
    `<button class="h-exp" onclick="exportTodoCsv()">⬇️ Exportar TODO o histórico CSV</button>`+
    hist.map(h=>`
    <div class="h-day">
      <div class="h-day-top">
        <strong>📅 ${h.data} — ${h.diaSem}</strong>
        <span>${h.regs.length} itens · ${h.motivo}</span>
      </div>
      ${h.regs.map(r=>`<div class="h-reg">
        <span class="h-reg-name">${r.produto}</span>
        <span class="setor-tag ${r.setor}" style="font-size:.58rem;padding:1px 5px">${r.setor}</span>
        <span class="h-reg-qty">${r.qty}</span>
      </div>`).join('')}
    </div>`).join('')+
    `<button class="h-clr" onclick="limpar()">🗑️ Limpar histórico</button>`;
}

function limpar(){
  if(!confirm('Apagar todo o histórico?')) return;
  hist=[]; localStorage.removeItem('mg_desp'); renderHist(); toast('Histórico apagado','err');
}

// ── RESUMO ──
function renderRes(){
  const el=document.getElementById('resContent');
  if(!hist.length){
    el.innerHTML=`<div class="empty"><div class="big">📊</div><p>Sem dados ainda.</p></div>`;
    return;
  }
  // Total geral
  let total=0, porSetor={PADARIA:0,CONFEITARIA:0,LANCHONETE:0}, porProd={};
  hist.forEach(h=>h.regs.forEach(r=>{
    total+=r.qty; porSetor[r.setor]=(porSetor[r.setor]||0)+r.qty;
    porProd[r.produto]=(porProd[r.produto]||{qty:0,setor:r.setor});
    porProd[r.produto].qty+=r.qty;
  }));
  const top5=Object.entries(porProd).sort((a,b)=>b[1].qty-a[1].qty).slice(0,5);

  el.innerHTML=`
  <div class="resumo-block">
    <h3>📊 Total por setor</h3>
    <div class="resumo-row" style="font-size:.95rem;font-weight:700;border-bottom:2px solid var(--gold-l);padding-bottom:8px;margin-bottom:4px">
      <span>🏪 TOTAL GERAL</span><span class="rqty" style="color:var(--brown)">${total.toFixed(3)}</span>
    </div>
    ${['PADARIA','CONFEITARIA','LANCHONETE'].map(s=>`
    <div class="resumo-row ${s}">
      <span>${ICO[s]} ${s}</span>
      <span class="rqty">${(porSetor[s]||0).toFixed(3)}</span>
    </div>`).join('')}
  </div>
  <div class="resumo-block">
    <h3>🔴 Top 5 mais desperdiçados</h3>
    ${top5.map(([nome,d],i)=>`
    <div class="resumo-row ${d.setor}">
      <span>${i+1}. ${nome}</span>
      <span class="rqty">${d.qty.toFixed(3)}</span>
    </div>`).join('')}
  </div>
  <div class="resumo-block">
    <h3>📅 Registros salvos</h3>
    <div class="resumo-row"><span>Total de dias registrados</span><span class="rqty" style="color:var(--brown)">${hist.length}</span></div>
    <div class="resumo-row"><span>Total de itens</span><span class="rqty" style="color:var(--brown)">${hist.reduce((a,h)=>a+h.regs.length,0)}</span></div>
  </div>`;
}

// ── TOAST ──
function toast(msg,type=''){
  const t=document.getElementById('toast');
  t.textContent=msg; t.className='toast on'+(type?' '+type:'');
  setTimeout(()=>t.className='toast',2800);
}
</script>
</body>
</html>
