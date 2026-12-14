
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>CONNECT</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#f6f6f6;color:#171717;font-family:-apple-system,Arial,sans-serif;min-height:100vh;display:grid;place-items:center;padding:22px}
main{width:100%;max-width:390px}
header{font-size:18px;font-weight:700;letter-spacing:3px;margin-bottom:65px}
h1{font-size:36px;letter-spacing:-1.5px;margin:0 0 12px}
p{color:#777;font-size:14px;line-height:1.6}
.card{background:white;border:1px solid #e8e8e8;border-radius:16px;padding:22px;margin-top:28px}
button{width:100%;border:0;border-radius:10px;padding:16px;background:#171717;color:white;font-size:15px;font-weight:600;margin-top:15px}
button:disabled{opacity:.5}
.status{margin-top:18px;font-size:13px;color:#777;line-height:1.5}
.link{display:none;overflow-wrap:anywhere;background:#f3f3f3;padding:12px;border-radius:8px;font-size:12px;margin-top:12px}
footer{text-align:center;color:#aaa;font-size:11px;margin-top:55px}
</style>
</head>
<body>
<main>
<header>CONNECT</header>
<h1>Два устройства.<br>Одна связь.</h1>
<p>Создай одноразовую ссылку для подтверждения подключения.</p>
<section class="card">
<strong>Новое подключение</strong>
<p>Ссылка действует 10 минут.</p>
<button id="create">Создать запрос</button>
<div class="status" id="status">Ожидание создания запроса</div>
<div class="link" id="link"></div>
</section>
<footer>CONNECT · 2026</footer>
</main>
<script>
const SUPABASE_URL="https://measdwcrvfnyzklywbot.supabase.co";
const SUPABASE_KEY="sb_publishable_rKv8fjcYqOFVYuPobmfRoA_67KmU_su";

const statusBox=document.getElementById("status");
const linkBox=document.getElementById("link");
document.getElementById("create").onclick=async()=>{
 const btn=document.getElementById("create");
 btn.disabled=true;
 statusBox.textContent="Создаём запрос...";
 try{
  const response=await fetch(SUPABASE_URL+"/rest/v1/rpc/create_connection",{
   method:"POST",
   headers:{
    "apikey":SUPABASE_KEY,
    "Authorization":"Bearer "+SUPABASE_KEY,
    "Content-Type":"application/json"
   },
   body:"{}"
  });
  if(!response.ok) throw new Error(await response.text());
  const id=await response.json();
  const link=location.origin+location.pathname+"?request="+id;
  linkBox.style.display="block";
  linkBox.textContent=link;
  await navigator.clipboard.writeText(link);
  statusBox.textContent="Запрос создан. Ссылка скопирована.";
 }catch(e){
  statusBox.textContent="Ошибка подключения: "+e.message;
 }finally{
  btn.disabled=false;
 }
};
</script>
</body>
</html>
