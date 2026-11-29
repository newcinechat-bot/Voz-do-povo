<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>A&C - Abaixo-Assinado Oficial</title>
<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:Inter,system-ui,Arial}
body{background:#E8EDF3;color:#0F172A;padding-bottom:20px}
.top{position:sticky;top:0;z-index:20;background:#0F172A;color:#fff;padding:12px 14px;display:flex;align-items:center;gap:10px}
.top .logo{width:42px;height:42px;border-radius:50%;background:linear-gradient(135deg,#FDE68A,#C9A227,#8B6D00);color:#000;display:flex;align-items:center;justify-content:center;font-weight:900;font-size:15px}
.wrap{max-width:560px;margin:0 auto;padding:12px}
.card{background:#fff;border-radius:22px;padding:16px;margin-bottom:12px;box-shadow:0 10px 30px rgba(0,0,0,.12)}
label{font-size:12px;font-weight:800;display:block;margin:9px 0 4px}
input,select,textarea{width:100%;padding:12px;border:1.5px solid #CBD5E1;border-radius:12px;font-size:15px}
.btn{border:none;border-radius:14px;padding:13px;font-weight:800;cursor:pointer;width:100%;font-size:14px;margin-bottom:8px}
.b-gold{background:linear-gradient(135deg,#FDE68A,#C9A227);color:#000}.b-vd{background:#16A34A;color:#fff}.b-az{background:#2563EB;color:#fff}.b-cz{background:#E2E8F0}.b-vm{background:#DC2626;color:#fff}
.bar{height:18px;background:#E2E8F0;border-radius:20px;overflow:hidden;margin:10px 0}.bar i{display:block;height:100%;background:linear-gradient(90deg,#FDE68A,#C9A227);text-align:center;font-size:11px;color:#000;line-height:18px;font-weight:800}
.item{display:flex;gap:10px;align-items:center;border-bottom:1px solid #E2E8F0;padding:10px 0}.item .inf{flex:1}
.badge{display:inline-block;padding:4px 10px;border-radius:20px;font-size:11px;font-weight:800;background:#DCFCE7;color:#166534}
canvas#canAss{border:2px dashed #C9A227;border-radius:12px;width:100%;height:140px;background:#FFFBEB;touch-action:none}
.secao{font-size:11px;font-weight:900;letter-spacing:2px;color:#C9A227;margin:14px 0 4px}
.alerta{background:#FEF2F2;border:2px solid #FCA5A5;border-radius:14px;padding:12px;font-size:13px;line-height:1.6;margin-bottom:12px}
.alerta-ok{background:#F0FDF4;border:2px solid #86EFAC;border-radius:14px;padding:12px;font-size:13px;line-height:1.6;margin-bottom:12px}
</style>
</head>
<body>
<div class="top"><div class="logo">A&C</div><div><b>A&C <span style="color:#FACC15">• Voz do Povo</span></b><div style="font-size:11px;color:#94A3B8">Abaixo-Assinado Oficial</div></div><button onclick="compartilhar()" style="margin-left:auto;background:#25D366;color:#fff;border:none;padding:9px 12px;border-radius:20px;font-weight:800;cursor:pointer">📲 Compartilhar</button></div>
<div class="wrap">
<div id="avisoLink"></div>
<div class="card" style="border:2px solid #C9A227">
<h3>🔗 LINK OFICIAL DO ABAIXO-ASSINADO</h3>
<p style="font-size:12px;color:#64748B;line-height:1.6">Cole aqui o link do Netlify depois de publicar. É esse link que vai para o grupo, não o arquivo do seu celular!</p>
<label>Link do Netlify (https://...)</label><input id="linkOficial" placeholder="Ex: https://abaixo-assinado-ac.netlify.app" oninput="salvarLink()">
<button class="btn b-cz" onclick="testarLink()">🔗 TESTAR MEU LINK</button>
<p id="linkAtualTxt" style="font-size:12px;color:#64748B;word-break:break-all"></p>
</div>
<div class="card" style="text-align:center;border:2px solid #C9A227">
<div style="font-size:44px">📝</div>
<h1 id="petTitulo" style="font-size:22px;line-height:1.3">Crie seu abaixo-assinado abaixo</h1>
<p style="font-size:12px;color:#64748B;margin-top:6px">Criado por <b id="petAutor">-</b> • <span id="petCidade">-</span> • <span id="petData">-</span></p>
<div style="margin-top:10px;display:flex;gap:6px;justify-content:center;flex-wrap:wrap"><span class="badge" id="petCat">📝 NOVA CAUSA</span><span class="badge" style="background:#FEF3C7;color:#92400E">🟢 ABERTO</span></div>
<div id="boxDestinoTop" style="margin-top:10px;background:#FFFBEB;border:1px solid #FDE68A;border-radius:12px;padding:10px;font-size:13px;display:none"><b>🎯 DESTINO:</b> <span id="destTop"></span><br><b>👤 REPRESENTANTE:</b> <span id="repTop"></span></div>
</div>
<div class="card"><h3>📖 Por que estamos assinando?</h3><p id="petTexto" style="font-size:14px;line-height:1.7;margin-top:8px;white-space:pre-line;color:#64748B">Nenhum texto cadastrado ainda.</p><div id="boxJust" style="display:none;margin-top:10px;background:#EFF6FF;border-radius:12px;padding:10px"><b>💡 Justificativa:</b><p id="petJust" style="font-size:13px;line-height:1.6;margin-top:4px"></p></div><div style="display:grid;grid-template-columns:1fr 1fr 1fr;gap:8px;text-align:center;margin-top:12px"><div style="background:#FFFBEB;border-radius:12px;padding:10px"><b style="font-size:22px" id="numAss">0</b><br><small style="color:#64748B">Assinaturas</small></div><div style="background:#F0FDF4;border-radius:12px;padding:10px"><b style="font-size:22px" id="numMeta">0</b><br><small style="color:#64748B">Meta</small></div><div style="background:#EFF6FF;border-radius:12px;padding:10px"><b style="font-size:22px" id="numPct">0%</b><br><small style="color:#64748B">Alcançado</small></div></div><div class="bar"><i id="barraPct" style="width:0%">0%</i></div><p style="font-size:12px;color:#64748B;text-align:center">Faltam <b id="faltam">0</b> para bater a meta!</p><p style="font-size:11px;color:#94A3B8;text-align:center">Código: <b id="codigoAuth">-</b></p></div>
<div class="card" style="border:2px solid #16A34A"><h3>✍️ Assinar Agora</h3><label>Nome Completo *</label><input id="sNome" placeholder="Digite seu nome completo"><label>Cidade / Bairro *</label><input id="sCidade" placeholder="Digite sua cidade / bairro"><label>Documento - só últimos 4 dígitos (opcional)</label><input id="sDoc" placeholder="Ex: **** 1234" maxlength="9"><label>WhatsApp (opcional)</label><input id="sWhats" placeholder="Digite seu WhatsApp" type="tel"><label>Comentário (opcional)</label><textarea id="sComent" rows="2" placeholder="Escreva seu comentário"></textarea><label>✍️ Assine com o dedo aqui *</label><canvas id="canAss"></canvas><div style="display:flex;gap:6px;margin-top:6px"><button class="btn b-cz" style="width:auto;margin:0" onclick="limparCanvas()">🧹 Limpar</button></div><label style="display:flex;gap:8px;align-items:flex-start;font-weight:400;font-size:13px"><input type="checkbox" id="sAceite" checked style="width:auto;margin-top:3px"> Concordo em assinar e autorizo meu nome aparecer no relatório oficial.</label><button class="btn b-vd" onclick="assinar()">✍️ ASSINAR AGORA</button></div>
<div class="card"><h3>📄 Relatório Oficial</h3><button class="btn b-gold" onclick="gerarRelatorio()">📄 GERAR RELATÓRIO OFICIAL (PDF)</button><button class="btn b-az" onclick="visualizarRelatorio()">👁️ PRÉVIA DO RELATÓRIO</button><button class="btn" style="background:#25D366;color:#fff" onclick="compartilhar()">📲 COMPARTILHAR NO WHATSAPP / GRUPO</button><button class="btn b-cz" onclick="copiarLink()">🔗 COPIAR LINK</button></div>
<div class="card"><div style="display:flex;justify-content:space-between;align-items:center"><h3>👥 Quem já assinou</h3><span class="badge" id="badgeTotal">0 pessoas</span></div><input id="buscaAss" placeholder="🔍 Buscar nome..." oninput="renderAss()" style="margin-top:10px"><div id="listaAss"></div></div>
<div class="card"><h3>⚙️ Criar Abaixo-Assinado Oficial</h3><div class="secao">📌 1 - CAUSA</div><label>Título *</label><input id="cTitulo" placeholder="Digite o título"><label>Categoria</label><select id="cCat"><option>🏥 Saúde</option><option>🛣️ Rua / Asfalto / Iluminação</option><option>🏫 Escola / Educação</option><option>🚌 Transporte</option><option>🌳 Meio Ambiente / Praça</option><option>🔒 Segurança</option><option>📝 Outros</option></select><label>Meta</label><input id="cMeta" type="number" placeholder="Ex: 500"><label>Texto - Problema *</label><textarea id="cTexto" rows="4" placeholder="Descreva o problema..."></textarea><label>Justificativa *</label><textarea id="cJust" rows="3" placeholder="Por que isso é importante?"></textarea><div class="secao">🎯 2 - DESTINO</div><label>Destino - Escolha</label><select id="cDestinoSel" onchange="ajustarDestino()"><option value="Prefeito Municipal">Prefeito Municipal</option><option value="Administrador Regional">Administrador Regional</option><option value="Secretário de Saúde">Secretário de Saúde</option><option value="Secretário de Educação">Secretário de Educação</option><option value="Diretor do Posto / Escola">Diretor do Posto / Escola</option><option value="Vereador / Deputado">Vereador / Deputado</option><option value="Governador">Governador</option><option value="Outro">Outro - Digitar nome livre</option></select><label>Nome / Cargo completo *</label><input id="cDestinoNome" placeholder="Ex: Administrador Regional Wagner Teixeira Lima de Souza"><label>Cidade / Estado</label><input id="cDestinoCidade" placeholder="Ex: Sobradinho - DF"><div class="secao">👤 3 - REPRESENTANTE</div><label>Nome do Representante *</label><input id="cRepNome" placeholder="Quem vai entregar?"><label>Telefone</label><input id="cRepTel" placeholder="Ex: (61) 99999-9999"><label>Cidade / Bairro</label><input id="cCidade" placeholder="Ex: Sobradinho - DF"><button class="btn b-gold" onclick="criarNovo()">+ CRIAR ABAIXO-ASSINADO OFICIAL</button><button class="btn b-cz" onclick="limparTudo()">🗑️ LIMPAR TUDO</button></div>
</div>
<div id="modalPrevia" style="display:none;position:fixed;inset:0;background:rgba(0,0,0,.85);z-index:99;overflow:auto;padding:12px"><div style="background:#fff;max-width:600px;margin:0 auto;border-radius:16px;padding:18px" id="conteudoPrevia"></div><button class="btn b-vm" onclick="document.getElementById('modalPrevia').style.display='none'" style="max-width:600px;margin:10px auto;display:block">✕ FECHAR</button></div>
<script>
var DB={};function load(){try{DB=JSON.parse(localStorage.getItem('ac_abaixo_v2_link')||'{}')}catch(e){DB={}};if(!DB.pet)DB.pet={titulo:'',autor:'',cidade:'',cat:'📝 NOVA CAUSA',meta:0,texto:'',just:'',destino:'',destinoCidade:'',repNome:'',repTel:'',data:'',[STRIPPED]
function save(){localStorage.setItem('ac_abaixo_v2_link',JSON.stringify(DB))}
function esc(s){return String(s||'').replace(/</g,'&lt;')}
function gerarCodigo(){return 'A&C-'+new Date().getFullYear()+'-'+Math.floor(1000+Math.random()*9000)}
function getLinkOficial(){
var salvo=localStorage.getItem('ac_link_oficial')||'';
if(salvo&&salvo.indexOf('http')===0)return salvo;
var atual=window.location.href;
if(atual.indexOf('file://')===0)return '';
return atual;
}
function salvarLink(){var v=document.getElementById('linkOficial').value.trim();localStorage.setItem('ac_link_oficial',v);atualizarAvisoLink()}
function testarLink(){var l=getLinkOficial();if(!l){alert('Ainda sem link oficial!\n\n1. Publica no Netlify Drop\n2. Cola o link https:// aqui\n3. Aperta TESTAR de novo');return}window.open(l,'_blank')}
function atualizarAvisoLink(){
var link=getLinkOficial();
var div=document.getElementById('avisoLink');
var inp=document.getElementById('linkOficial');
var salvo=localStorage.getItem('ac_link_oficial')||'';
if(salvo)inp.value=salvo;
if(!link){
div.innerHTML='<div class="alerta">⚠️ <b>ATENÇÃO - SEM LINK PÚBLICO!</b><br>Você está abrindo o arquivo direto do celular (file://). Ninguém mais consegue abrir!<br><br><b>Faça isso:</b> 1. Vai em <b>app.netlify.com/drop</b> 2. Arrasta esse arquivo 3. Cola o link https:// aqui em cima!<br>Enquanto não tiver link, o compartilhar vai mandar só o texto, sem link.</div>';
document.getElementById('linkAtualTxt').innerText='';
}else{
div.innerHTML='<div class="alerta-ok">✅ <b>Link oficial ativo!</b><br>As pessoas vão entrar por esse link. Pode compartilhar tranquilo!</div>';
document.getElementById('linkAtualTxt').innerText='Link atual: '+link;
}
}
function renderPet(){
var tem=DB.pet.titulo&&DB.pet.titulo.trim()!=='';
document.getElementById('petTitulo').innerText=tem?DB.pet.titulo:'Crie seu abaixo-assinado abaixo';
document.getElementById('petAutor').innerText=DB.pet.repNome||DB.pet.autor||'-';
document.getElementById('petCidade').innerText=DB.pet.cidade||'-';
document.getElementById('petData').innerText=DB.pet.data||'-';
document.getElementById('petCat').innerText=DB.pet.cat||'📝 NOVA CAUSA';
document.getElementById('petTexto').innerText=DB.pet.texto||'Nenhum texto cadastrado ainda. Crie sua causa abaixo.';
document.getElementById('petTexto').style.color=DB.pet.texto?'#0F172A':'#64748B';
if(DB.pet.just){document.getElementById('boxJust').style.display='block';document.getElementById('petJust').innerText=DB.pet.just}else{document.getElementById('boxJust').style.display='none'}
if(DB.pet.destino){document.getElementById('boxDestinoTop').style.display='block';document.getElementById('destTop').innerText=DB.pet.destino+(DB.pet.destinoCidade?' - '+DB.pet.destinoCidade:'');document.getElementById('repTop').innerText=(DB.pet.repNome||'-')+(DB.pet.repTel?' - '+DB.pet.repTel:'')}else{document.getElementById('boxDestinoTop').style.display='none'}
var total=DB.assinaturas.length;var meta=DB.pet.meta||0;var pct=meta>0?Math.min(100,Math.round(total/meta*100)):0;
document.getElementById('numAss').innerText=total;document.getElementById('numMeta').innerText=meta;document.getElementById('numPct').innerText=pct+'%';
document.getElementById('barraPct').style.width=pct+'%';document.getElementById('barraPct').innerText=pct+'%';
document.getElementById('faltam').innerText=Math.max(0,meta-total);document.getElementById('badgeTotal').innerText=total+' pessoas';
document.getElementById('codigoAuth').innerText=DB.pet.codigo||'-';
}
function ajustarDestino(){var v=document.getElementById('cDestinoSel').value;var campo=document.getElementById('cDestinoNome');if(v!=='Outro'&&!campo.value){campo.value=v+' de '+(document.getElementById('cCidade').value||'')}if(v==='Outro'){campo.value='';campo.placeholder='Digite o nome completo';campo.focus()}}
var canvas=document.getElementById('canAss');var ctx=canvas.getContext('2d');var desenhando=false;var temAss=false;
function resizeCanvas(){var r=canvas.getBoundingClientRect();canvas.width=r.width*2;canvas.height=140*2;ctx.lineWidth=3;ctx.strokeStyle='#0F172A';ctx.lineCap='round';ctx.scale(2,2)}
function pos(e){var r=canvas.getBoundingClientRect();var t=e.touches?e.touches[0]:e;return {x:t.clientX-r.left,y:t.clientY-r.top}}
canvas.addEventListener('mousedown',function(e){desenhando=true;temAss=true;var p=pos(e);ctx.beginPath();ctx.moveTo(p.x,p.y)});
canvas.addEventListener('mousemove',function(e){if(!desenhando)return;var p=pos(e);ctx.lineTo(p.x,p.y);ctx.stroke()});
window.addEventListener('mouseup',function(){desenhando=false});
canvas.addEventListener('touchstart',function(e){e.preventDefault();desenhando=true;temAss=true;var p=pos(e);ctx.beginPath();ctx.moveTo(p.x,p.y)},{passive:false});
canvas.addEventListener('touchmove',function(e){e.preventDefault();if(!desenhando)return;var p=pos(e);ctx.lineTo(p.x,p.y);ctx.stroke()},{passive:false});
canvas.addEventListener('touchend',function(){desenhando=false});
function limparCanvas(){ctx.clearRect(0,0,canvas.width,canvas.height);temAss=false}
function assinar(){
if(!DB.pet.titulo){alert('Primeiro crie um abaixo-assinado abaixo!');return}
var nome=document.getElementById('sNome').value.trim();var cidade=document.getElementById('sCidade').value.trim();var doc=document.getElementById('sDoc').value.trim();var whats=document.getElementById('sWhats').value.trim();var coment=document.getElementById('sComent').value.trim();var aceite=document.getElementById('sAceite').checked;
if(!nome){alert('Coloque seu nome completo!');return}if(nome.length<3){alert('Nome muito curto!');return}if(!cidade){alert('Coloque sua cidade / bairro!');return}if(!temAss){alert('Assine com o dedo no quadrado dourado! ✍️');return}if(!aceite){alert('Precisa aceitar!');return}
var ja=DB.assinaturas.find(function(a){return a.nome.toLowerCase()===nome.toLowerCase()});if(ja){alert('Você já assinou! Obrigado!');return}
var img=canvas.toDataURL('image/png');var agora=new Date();var dataStr=agora.toLocaleDateString('pt-BR')+' '+agora.toLocaleTimeString('pt-BR',{hour:'2-digit',minute:'2-digit'});
DB.assinaturas.push({nome:nome,cidade:cidade,doc:doc,whats:whats,coment:coment,data:dataStr,[STRIPPED]
document.getElementById('sNome').value='';document.getElementById('sComent').value='';document.getElementById('sWhats').value='';document.getElementById('sDoc').value='';
alert('✅ OBRIGADO, '+nome.split(' ')[0]+'! Sua assinatura foi registrada!');compartilhar()}
function renderAss(){var busca=(document.getElementById('buscaAss').value||'').toLowerCase();var d=document.getElementById('listaAss');var lista=DB.assinaturas.filter(function(a){return a.nome.toLowerCase().indexOf(busca)>-1||a.cidade.toLowerCase().indexOf(busca)>-1});d.innerHTML=lista.slice(0,100).map(function(a,i){var inicial=a.nome.charAt(0).toUpperCase();var cores=['#FDE68A','#BFDBFE','#FBCFE8','#A7F3D0','#DDD6FE'];var cor=cores[i%cores.length];return '<div class="item"><div style="width:42px;height:42px;background:'+cor+';border-radius:50%;display:flex;align-items:center;justify-content:center;font-weight:900">'+inicial+'</div><div class="inf"><b>'+esc(a.nome)+'</b><br><small style="color:#64748B">'+esc(a.cidade)+' • '+a.data+(a.doc?' • Doc: **** '+esc(a.doc):'')+'</small>'+(a.coment?'<br><small>💬 "'+esc(a.coment)+'"</small>':'')+(a.ass?'<br><img src="'+a.ass+'" style="height:30px;border:1px solid #E2E8F0;border-radius:6px;margin-top:4px;background:#fff">':'')+'</div><span style="font-size:20px">✅</span></div>'}).join('')||'<p style="font-size:13px;color:#64748B;padding:10px;text-align:center">Nenhuma assinatura ainda.</p>'}
function htmlRelatorio(){
if(!DB.pet.titulo){alert('Crie um abaixo-assinado primeiro!');return ''}
var dataHoje=new Date().toLocaleDateString('pt-BR',{day:'2-digit',month:'long',year:'numeric'});
var total=DB.assinaturas.length;var html='';
html+='<div style="font-family:Arial;text-align:center;border-bottom:3px solid #C9A227;padding-bottom:10px"><div style="width:62px;height:62px;border-radius:50%;background:linear-gradient(135deg,#FDE68A,#C9A227,#8B6D00);color:#000;display:flex;align-items:center;justify-content:center;font-weight:900;font-size:22px;margin:0 auto">A&C</div><div style="font-weight:900;letter-spacing:3px;margin-top:6px">A&C • VOZ DO POVO</div><div style="font-size:11px;color:#64748B">ABAIXO-ASSINADO OFICIAL</div></div>';
html+='<h1 style="text-align:center;font-size:22px;margin:16px 0">ABAIXO-ASSINADO</h1>';
html+='<p><b>Ao Excelentíssimo Senhor(a) '+esc(DB.pet.destino||'Autoridade')+'</b><br>'+esc(DB.pet.destinoCidade||'')+'</p>';
html+='<p style="margin-top:12px;line-height:1.7">Nós, cidadãos abaixo-assinados, brasileiros, residentes e domiciliados em <b>'+esc(DB.pet.cidade||'')+'</b>, solicitamos a Vossa Excelência a(s) seguinte(s):</p>';
html+='<p style="text-align:center;font-weight:900;font-size:17px;margin:12px 0;line-height:1.4">'+esc(DB.pet.titulo)+'</p>';
html+='<p style="line-height:1.7"><b>Descrição:</b><br>'+esc(DB.pet.texto)+'</p>';
html+='<p style="line-height:1.7;margin-top:10px"><b>Justificativa:</b><br>'+esc(DB.pet.just)+'</p>';
html+='<p style="line-height:1.7;margin-top:10px">Na certeza de termos nosso(s) pleito(s) atendido(s), encaminhamos este documento em folhas numeradas e assinadas por todos os cidadãos.</p>';
html+='<p style="line-height:1.7;margin-top:10px">Nomeamos o Sr(a). <b>'+esc(DB.pet.repNome)+'</b> - Telefone: <b>'+esc(DB.pet.repTel)+'</b> como nosso representante.</p>';
html+='<p style="text-align:center;margin-top:14px">'+esc(DB.pet.cidade)+', '+dataHoje+'</p>';
html+='<div style="border:1px solid #C9A227;border-radius:10px;padding:10px;margin-top:12px;text-align:center;background:#FFFBEB"><b>Total: '+total+'</b> • Meta: '+DB.pet.meta+' • Código: <b>'+DB.pet.codigo+'</b></div>';
html+='<h2 style="margin-top:18px;font-size:16px">LISTA DE ASSINATURAS</h2>';
html+='<table style="width:100%;border-collapse:collapse;font-size:12px;margin-top:8px"><thead><tr><th style="border:1px solid #000;padding:6px">Nº</th><th style="border:1px solid #000;padding:6px">NOME</th><th style="border:1px solid #000;padding:6px">DOCUMENTO</th><th style="border:1px solid #000;padding:6px">CIDADE</th><th style="border:1px solid #000;padding:6px">ASSINATURA</th></tr></thead><tbody>';
DB.assinaturas.forEach(function(a,i){html+='<tr><td style="border:1px solid #000;padding:6px;text-align:center">'+(i+1)+'</td><td style="border:1px solid #000;padding:6px">'+esc(a.nome)+'</td><td style="border:1px solid #000;padding:6px">'+(a.doc?'**** '+esc(a.doc):'-')+'</td><td style="border:1px solid #000;padding:6px">'+esc(a.cidade)+'</td><td style="border:1px solid #000;padding:6px;text-align:center">'+(a.ass?'<img src="'+a.ass+'" style="height:32px">':'')+'</td></tr>'});
if(DB.assinaturas.length===0){for(var k=1;k<=15;k++){html+='<tr><td style="border:1px solid #000;padding:10px;text-align:center">'+k+'</td><td style="border:1px solid #000;padding:10px"></td><td style="border:1px solid #000;padding:10px"></td><td style="border:1px solid #000;padding:10px"></td><td style="border:1px solid #000;padding:10px"></td></tr>'}}
html+='</tbody></table><p style="font-size:11px;color:#64748B;text-align:center;margin-top:10px">A&C Voz do Povo • Código: '+DB.pet.codigo+'</p>';
return html;
}
function visualizarRelatorio(){var h=htmlRelatorio();if(!h)return;document.getElementById('conteudoPrevia').innerHTML=h+'<button class="btn" style="background:#16A34A;color:#fff;margin-top:14px" onclick="gerarRelatorio()">📄 GERAR PDF / IMPRIMIR</button>';document.getElementById('modalPrevia').style.display='block'}
function gerarRelatorio(){var h=htmlRelatorio();if(!h)return;var w=window.open('','_blank');w.document.write('<html><head><title>Relatório Oficial</title><style>body{font-family:Arial;padding:20px;max-width:800px;margin:0 auto}</style></head><body>'+h+'<script>window.onload=function(){window.print()}<\/script></body></html>');w.document.close()}
function compartilhar(){
if(!DB.pet.titulo){alert('Primeiro crie seu abaixo-assinado abaixo!');return}
var link=getLinkOficial();
var txt='📝 ABAIXO-ASSINADO OFICIAL - ASSINE AGORA!\n\n'+DB.pet.titulo+'\n\nPara: '+DB.pet.destino+'\n'+(DB.pet.texto||'').slice(0,200)+'...\n\n✅ Já temos '+DB.assinaturas.length+' de '+DB.pet.meta+' assinaturas!\n\n';
if(link){txt+='👉 Assine aqui: '+link+'\n\n'}else{txt+='⚠️ Abra o link oficial que está no topo do app!\n\n'}
txt+='Compartilha no grupo! Juntos somos mais fortes! 💪';
var url='https://wa.me/?text='+encodeURIComponent(txt);
window.open(url,'_blank');
}
function copiarLink(){var l=getLinkOficial();if(!l){alert('Ainda sem link oficial! Publica no Netlify e cola aqui em cima!');return}navigator.clipboard.writeText(l);alert('Link copiado! Cola no grupo! 🔗\n\n'+l)}
function criarNovo(){
var titulo=document.getElementById('cTitulo').value.trim();var cat=document.getElementById('cCat').value;var meta=parseInt(document.getElementById('cMeta').value)||0;var texto=document.getElementById('cTexto').value.trim();var just=document.getElementById('cJust').value.trim();var destino=document.getElementById('cDestinoNome').value.trim();var destinoCidade=document.getElementById('cDestinoCidade').value.trim();var repNome=document.getElementById('cRepNome').value.trim();var repTel=document.getElementById('cRepTel').value.trim();var cidade=document.getElementById('cCidade').value.trim();
if(!titulo){alert('Coloque o título!');return}if(!texto){alert('Coloque o texto!');return}if(!just){alert('Coloque a justificativa!');return}if(!destino){alert('Coloque o destino!');return}if(!repNome){alert('Coloque o representante!');return}
if(DB.assinaturas.length>0){if(!confirm('Criar novo? Vai zerar as '+DB.assinaturas.length+' assinaturas.'))return}
var agora=new Date();var dataStr=agora.toLocaleDateString('pt-BR');
DB.pet={titulo:titulo,autor:repNome,cidade:cidade,cat:cat,meta:meta,texto:texto,just:just,destino:destino,destinoCidade:destinoCidade,repNome:repNome,repTel:repTel,data:dataStr,[STRIPPED] oficial criado! 🎉\n\nDestino: '+destino+'\nCódigo: '+DB.pet.codigo)}
function limparTudo(){if(confirm('Apagar TUDO?')){localStorage.removeItem('ac_abaixo_v2_link');localStorage.removeItem('ac_link_oficial');location.reload()}}
load();renderPet();renderAss();atualizarAvisoLink();setTimeout(resizeCanvas,300);window.addEventListener('resize',resizeCanvas);
</script>
</body>
</html>
