<!doctype html>
<html lang="vi">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Video AI — Dịch vụ làm video chúc mừng sinh nhật (20.000₫)</title>
  <meta name="description" content="Dịch vụ làm video AI: nhóm các anh da đen chúc mừng sinh nhật. Upload ảnh, nhập tên, thanh toán 20k, nhận video qua Email hoặc Zalo."/>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap" rel="stylesheet">
  <style>
    /* GIỮ NGUYÊN CSS */
    :root{
      --bg:#f6fbff; --card:#ffffff; --accent:#1373e6; --muted:#6b7c93; --radius:14px; --accent-2:#67a8ff;
    }
    *{box-sizing:border-box}
    body{font-family:Inter,system-ui,Arial;margin:0;padding:28px;background:linear-gradient(180deg,#f6fbff,#eef6ff);color:#082235;}
    .wrap{width:100%;max-width:1100px;margin:0 auto}
    header{display:flex;gap:16px;align-items:center;margin-bottom:20px}
    .logo{width:72px;height:72px;border-radius:14px;background:linear-gradient(135deg,var(--accent),var(--accent-2));display:flex;align-items:center;justify-content:center;color:#fff;font-weight:800;font-size:20px;box-shadow:0 8px 24px rgba(19,115,230,0.18)}
    h1{margin:0;font-size:22px}
    p.lead{margin:4px 0 0 0;color:var(--muted)}

    .grid{display:grid;grid-template-columns:1fr 380px;gap:22px}
    .card{background:var(--card);padding:18px;border-radius:var(--radius);box-shadow:0 10px 30px rgba(8,34,53,0.06)}

    label{display:block;margin-top:12px;font-weight:600;color:#0b2a44}
    input[type="text"], input[type="email"], input[type="file"], select, textarea, button{
      width:100%;padding:12px;border-radius:10px;border:1px solid #e6eef8;margin-top:8px;font-size:15px;background:transparent;color:inherit;
    }
    textarea{min-height:110px;resize:vertical}
    .small{font-size:13px;color:var(--muted)}

    .price{display:inline-block;padding:8px 12px;border-radius:10px;background:linear-gradient(90deg,#eaf4ff,#d8ecff);color:var(--accent);font-weight:800}
    .btn{display:inline-block;padding:12px;border-radius:10px;border:none;background:var(--accent);color:#fff;font-weight:700;cursor:pointer;text-align:center}
    .btn.ghost{background:#fff;border:1px solid #e6eef8;color:var(--accent)}

    .video-wrap{position:relative;padding-bottom:56.25%;height:0;overflow:hidden;border-radius:10px}
    .video-wrap iframe{position:absolute;top:0;left:0;width:100%;height:100%;border-radius:10px}

    .uploader{display:flex;gap:12px;align-items:center}
    .thumb{width:120px;height:120px;border-radius:10px;object-fit:cover;border:1px solid #e6eef8;background:#f8fbff}
    .meta{flex:1}

    .qr-img{width:220px;height:220px;border-radius:12px;border:1px solid #e6eef8;display:block;margin:12px auto;background:#ffffff;padding:8px}

    /* fireworks canvas */
    #fireworks{position:fixed;left:0;top:0;pointer-events:none;width:100%;height:100%;z-index:999}

    @media (max-width:980px){
      .grid{grid-template-columns:1fr}
      .qr-img{width:200px;height:200px}
    }
  </style>
</head>
<body>
  <canvas id="fireworks"></canvas>
  <div class="wrap">
    <header>
      <div class="logo">AI</div>
      <div>
        <h1>DỊCH VỤ VIDEO AI — Nhóm anh da đen chúc mừng sinh nhật</h1>
        <p class="lead">Video vui nhộn, ghép ảnh theo yêu cầu — <strong>Đồng giá: 20.000₫</strong></p>
      </div>
    </header>

    <div class="grid">
      <div>
        <section class="card">
          <h2 style="color:var(--accent);margin:0 0 8px 0">Video mẫu</h2>
          <div class="video-wrap">
            <iframe src="https://www.youtube.com/embed/fwrFGH_h7Gc" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
          </div>
          <p class="small" style="margin-top:8px">Mẫu tham khảo phong cách clip (vui nhộn). Bạn có thể yêu cầu thay đổi nội dung lời chúc trong phần <em>Lời nhắn</em>.</p>
        </section>

        <section class="card" aria-label="Đặt hàng">
          <h2 style="color:var(--accent);margin:0 0 6px 0">Đặt làm video — 20.000₫</h2>
          <p class="small">Điền thông tin, quét QR để chuyển khoản, xác nhận — chúng tôi làm thủ công và gửi video trong vòng 24 giờ.</p>

          <form id="orderForm" enctype="multipart/form-data" autocomplete="off">
            <label for="customer_name">Họ & tên khách hàng <span style="color:#d00">*</span></label>
            <input id="customer_name" name="customer_name" type="text" required placeholder="Nguyễn Văn A">

            <label for="birthday_name">Tên người được chúc <span style="color:#d00">*</span></label>
            <input id="birthday_name" name="birthday_name" type="text" required placeholder="Ví dụ: Minh">

            <div style="display:flex;gap:12px;flex-wrap:wrap">
              <div style="flex:1">
                <label for="email">Email liên hệ</label>
                <input id="email" name="email" type="email" placeholder="you@example.com">
              </div>
              <div style="width:160px">
                <label for="zalo">Số Zalo</label>
                <input id="zalo" name="zalo" type="text" placeholder="0947262458">
              </div>
            </div>

            <label for="message">Lời nhắn cho clip (tùy chọn)</label>
            <textarea id="message" name="message" placeholder="Ví dụ: Chúc mừng sinh nhật Minh! Chúc bạn luôn vui vẻ."></textarea>

            <label>Ảnh khách hàng (bắt buộc để ghép)</label>
            <div class="uploader">
              <div>
                <img id="preview" class="thumb" alt="Preview" src="data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='360' height='360'><rect width='100%25' height='100%25' fill='%23f8fbff'/><text x='50%25' y='50%25' dominant-baseline='middle' text-anchor='middle' fill='%236b7c93' font-size='20'>Chưa có ảnh</text></svg>">
              </div>
              <div class="meta">
                <input id="user_image" name="user_image" type="file" accept="image/*" required>
                <div class="small">Chọn ảnh rõ mặt (jpg/png). Ảnh lớn sẽ cho kết quả tốt hơn. Tối đa 5MB.</div>
              </div>
            </div>

            <label for="payment_image">(Tùy chọn) Ảnh chụp màn hình chuyển khoản</label>
            <input id="payment_image" name="payment_image" type="file" accept="image/*">

            <div style="display:flex;justify-content:space-between;align-items:center;margin-top:12px">
              <div>
                <div class="small">Giá cố định</div>
                <div class="price">20.000₫</div>
              </div>
              <div class="small">Thanh toán: MB Bank</div>
            </div>

            <div style="margin-top:14px;display:flex;gap:10px;flex-wrap:wrap">
              <button type="button" id="btnShowPay" class="btn">Tiếp tục thanh toán</button>
              <button type="reset" class="btn ghost">Xóa form</button>
            </div>
          </form>
        </section>

        <section class="card" id="confirmNote" style="display:none">
          <h3 style="color:var(--accent);margin:0">Cảm ơn — Đơn hàng đã được gửi</h3>
          <p class="small">Chúng tôi đã nhận được thông tin. Video sẽ được xử lý thủ công và gửi về Email hoặc Zalo trong vòng 24 giờ.</p>
          <div class="small">Liên hệ hỗ trợ Zalo: <a href="https://zalo.me/0947262458" target="_blank">0947262458</a> — Email: <strong>minhhung932008@gmail.com</strong></div>
        </section>
      </div>

      <aside>
        <div class="card">
          <div style="display:flex;align-items:center;justify-content:space-between">
            <div>
              <div class="small">Gói</div>
              <div style="font-size:20px;font-weight:800">Video AI Sinh Nhật</div>
            </div>
            <div style="text-align:right">
              <div class="small">Giá</div>
              <div class="price">20.000₫</div>
            </div>
          </div>

          <hr style="border:none;border-top:1px solid #f1f8ff;margin:14px 0">

          <div>
            <h4 style="margin:0 0 6px 0;color:var(--accent)">Thanh toán</h4>
            <div style="padding:12px;border-radius:10px;background:#f7fbff;border:1px solid #e6f4ff">
              <div><strong>Ngân hàng:</strong> MB Bank</div>
              <div><strong>Chủ TK:</strong> LE MINH HUNG</div>
              <div><strong>Số TK:</strong> 7862583813845</div>
              <div class="small" style="margin-top:6px"><strong>Số tiền:</strong> 20.000₫</div>
            </div>

            <div id="paymentCard" style="display:none;margin-top:12px;text-align:center">
              <p class="small">Quét mã VietQR để thanh toán nhanh</p>
              <img id="qrImg" class="qr-img" alt="VietQR thanh toán" src="" />
              <p class="small">Hoặc chuyển khoản thủ công; nội dung: <em>VIDEOAI - <tên khách></em></p>
              <div style="display:flex;gap:8px;justify-content:center;margin-top:8px">
                <button id="btnIpaid" class="btn">Tôi đã chuyển khoản — Xác nhận</button>
                <button id="btnBack" class="btn ghost">Quay lại</button>
              </div>
            </div>

            <div id="afterPaid" style="display:none;margin-top:12px">
              <div class="small">Đã xác nhận thanh toán. Chọn cách nhận video:</div>
              <select id="finalMethod" style="width:100%;padding:10px;border-radius:8px;border:1px solid #e6eef8;margin-top:8px">
                <option value="email">Gửi về Email</option>
                <option value="zalo">Gửi về Zalo</option>
              </select>
              <button id="btnSubmitOrder" class="btn" style="margin-top:12px;width:100%">Hoàn tất & Gửi đơn</button>
              <div id="orderResult" class="small" style="margin-top:10px;color:var(--muted)"></div>
            </div>
          </div>
        </div>

        <div class="card" style="margin-top:14px;text-align:center">
          <h4 style="margin:0 0 8px 0;color:var(--accent)">Hỗ trợ</h4>
          <a class="btn ghost" href="https://zalo.me/0947262458" target="_blank" rel="noopener">Chat Zalo: 0947262458</a>
          <p class="small" style="margin-top:8px">Email: <strong>minhhung932008@gmail.com</strong></p>
        </div>
      </aside>
    </div>

    <footer style="margin-top:18px;text-align:center;color:var(--muted);font-size:13px"></footer>
  </div>

<script>
// ====================================================================
// ====================================================================
// CONFIG TELEGRAM (ĐÂY LÀ KHÓA CÔNG KHAI, CÓ RỦI RO BẢO MẬT)
const TELEGRAM_TOKEN = '8298657904:AAHSZxSosF8q0FHhOGkRg2fgccLObgdSn8';
const TELEGRAM_CHAT_ID = '5669336093';
// ====================================================================
// ====================================================================

// CONFIG
const AMOUNT = 20000;
const BANK_CODE = 'MB';
const ACCOUNT = '7862583813845';
const ACCOUNT_NAME = 'LE MINH HUNG';
const MAX_FILE_SIZE = 5 * 1024 * 1024; // 5MB limit for Telegram sendPhoto

// DOM
const userImageInput = document.getElementById('user_image');
const paymentImageInput = document.getElementById('payment_image');
const preview = document.getElementById('preview');
const btnShowPay = document.getElementById('btnShowPay');
const btnBack = document.getElementById('btnBack');
const btnIpaid = document.getElementById('btnIpaid');
const btnSubmitOrder = document.getElementById('btnSubmitOrder');
const qrImg = document.getElementById('qrImg');
const afterPaid = document.getElementById('afterPaid');
const confirmNote = document.getElementById('confirmNote');
const orderResult = document.getElementById('orderResult');
const finalMethod = document.getElementById('finalMethod');

// helper: build VietQR image
function buildVietQR(amount, account, addInfo){
  const base = 'https://img.vietqr.io/image/';
  const info = encodeURIComponent(addInfo || '');
  return `${base}${BANK_CODE}-${account}-compact.png?amount=${encodeURIComponent(amount)}&addInfo=${info}`;
}

// helper: placeholder SVG
function placeholderSVG(){
  return 'data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="360" height="360"><rect width="100%" height="100%" fill="%23f8fbff"/><text x="50%" y="50%" dominant-baseline="middle" text-anchor="middle" fill="%236b7c93" font-size="20">Chưa có ảnh</text></svg>';
}

// ====================================================================
// CORE: Gửi thông tin văn bản tới Telegram (sendMessage)
// ====================================================================
async function sendOrderMessage(order) {
    const apiURL = `https://api.telegram.org/bot${TELEGRAM_TOKEN}/sendMessage`;
    
    // Xây dựng nội dung tin nhắn Markdown
    let message = `🔔 *ĐƠN HÀNG MỚI (VIDEO AI)* 🔔\n\n`;
    message += `*Mã Đơn:* \`${order.id}\`\n`;
    message += `*Giá trị:* 20.000₫\n`;
    message += `*Trạng thái:* Đã xác nhận thanh toán\n`;
    message += `*Thời gian:* ${new Date().toLocaleString('vi-VN')}\n\n`;

    message += `*THÔNG TIN KHÁCH HÀNG:*\n`;
    message += `• *Khách hàng:* ${order.customer}\n`;
    message += `• *Người được chúc:* ${order.birthday}\n`;
    message += `• *Email:* ${order.email || '_Không có_'}\n`;
    message += `• *Zalo:* ${order.zalo || '_Không có_'}\n`;
    message += `• *Lời nhắn:* ${order.message || '_Không có_'}\n`;
    message += `• *Nhận video qua:* ${order.method}\n`;
    
    const payload = {
        chat_id: TELEGRAM_CHAT_ID,
        text: message,
        parse_mode: 'Markdown'
    };

    const response = await fetch(apiURL, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(payload)
    });
    
    const data = await response.json();
    if (!response.ok) {
        console.error('Telegram API Message Error:', data);
        throw new Error(`Lỗi gửi văn bản (${response.status}): ${data.description || 'Vui lòng kiểm tra Console (F12). Có thể bị lỗi CORS.'}`);
    }
    return data;
}

// ====================================================================
// CORE: Gửi ảnh tới Telegram bằng sendPhoto (dùng FormData)
// ====================================================================
async function sendPhotoMessage(file, caption) {
    if (!file) return;

    if (file.size > MAX_FILE_SIZE) {
        throw new Error(`File "${file.name}" quá lớn (${(file.size / 1024 / 1024).toFixed(2)}MB). Giới hạn tối đa là 5MB.`);
    }

    const apiURL = `https://api.telegram.org/bot${TELEGRAM_TOKEN}/sendPhoto`;
    
    const formData = new FormData();
    formData.append('chat_id', TELEGRAM_CHAT_ID);
    formData.append('caption', caption);
    formData.append('photo', file, file.name); // Tải lên file ảnh

    const response = await fetch(apiURL, {
        method: 'POST',
        body: formData // Quan trọng: Không cần headers Content-Type, trình duyệt sẽ tự đặt
    });

    const data = await response.json();
    if (!response.ok) {
        console.error('Telegram API Photo Error:', data);
        throw new Error(`Lỗi gửi ảnh (${response.status}): ${data.description || 'Lỗi không xác định. Thường gặp do CORS hoặc File quá lớn.'}`);
    }
    return data;
}
// ====================================================================


// Sự kiện: Preview ảnh
userImageInput.addEventListener('change', (e)=>{
  const f = e.target.files[0];
  if(!f) { preview.src = placeholderSVG(); return; }
  const reader = new FileReader();
  reader.onload = function(ev){ preview.src = ev.target.result; }
  reader.readAsDataURL(f);
});

// Sự kiện: Hiện phần thanh toán
btnShowPay.addEventListener('click', ()=>{
  const customer = document.getElementById('customer_name').value.trim();
  const birthday = document.getElementById('birthday_name').value.trim();
  const email = (document.getElementById('email').value || '').trim();
  const zalo = (document.getElementById('zalo').value || '').trim();
  if(!customer || !birthday){ alert('Vui lòng điền họ tên khách và tên người được chúc.'); return; }
  if(!email && !zalo){ if(!confirm('Bạn chưa nhập email/zalo. Tiếp tục chấp nhận không có thông tin liên hệ?')) return; }
  if(!userImageInput.files.length){ alert('Vui lòng upload ảnh khách hàng.'); return; }
  const addInfo = `VIDEOAI - ${customer}`;
  qrImg.src = buildVietQR(AMOUNT, ACCOUNT, addInfo);
  document.getElementById('paymentCard').style.display = 'block';
  window.scrollTo({top:document.getElementById('paymentCard').offsetTop - 40, behavior:'smooth'});
});

// Sự kiện: Quay lại
btnBack.addEventListener('click', ()=>{ document.getElementById('paymentCard').style.display='none'; });

// Sự kiện: Đã thanh toán
btnIpaid.addEventListener('click', ()=>{
  document.getElementById('paymentCard').style.display='none';
  afterPaid.style.display='block';
  afterPaid.scrollIntoView({behavior:'smooth'});
});

// Sự kiện: Hoàn tất & Gửi đơn (Gửi Telegram)
btnSubmitOrder.addEventListener('click', async ()=>{
  btnSubmitOrder.disabled = true; orderResult.style.color='#6b7c93'; orderResult.textContent='Đang gửi thông tin lên Telegram...';
  try{
    const customer = document.getElementById('customer_name').value.trim();
    const birthday = document.getElementById('birthday_name').value.trim();
    const email = (document.getElementById('email').value || '').trim();
    const zalo = (document.getElementById('zalo').value || '').trim();
    const message = (document.getElementById('message').value || '').trim();
    const method = finalMethod.value;
    if(method === 'email' && !email){ orderResult.textContent=''; alert('Bạn chọn nhận qua Email, vui lòng nhập Email.'); btnSubmitOrder.disabled=false; return; }
    if(method === 'zalo' && !zalo){ orderResult.textContent=''; alert('Bạn chọn nhận qua Zalo, vui lòng nhập số Zalo.'); btnSubmitOrder.disabled=false; return; }

    const id = 'ORD' + Date.now().toString(36).toUpperCase();
    
    const order = { id, customer, birthday, email, zalo, message, method, amount: AMOUNT, bank: 'MB Bank', account: ACCOUNT, account_name: ACCOUNT_NAME };

    // B1: GỬI THÔNG TIN VĂN BẢN TRƯỚC
    await sendOrderMessage(order);
    orderResult.textContent='Đang gửi ảnh khách hàng (1/2)...';

    // B2: GỬI ẢNH KHÁCH HÀNG (Sử dụng sendPhoto)
    const userFile = userImageInput.files[0];
    const userCaption = `📸 *Ảnh Khách Hàng* - Mã Đơn: ${id}`;
    await sendPhotoMessage(userFile, userCaption);
    
    // B3: GỬI ẢNH THANH TOÁN (Sử dụng sendPhoto, nếu có)
    const paymentFile = paymentImageInput.files[0];
    if(paymentFile){
        orderResult.textContent='Đang gửi ảnh thanh toán (2/2)...';
        const payCaption = `💰 *Ảnh Chuyển Khoản* - Mã Đơn: ${id}`;
        await sendPhotoMessage(paymentFile, payCaption);
    }
    
    // Xử lý sau khi gửi thành công
    orderResult.style.color = '#044b1a';
    orderResult.innerHTML = `Gửi thành công! Đơn <strong>${id}</strong> đã được gửi tới Telegram. Video sẽ hoàn thành trong <strong>24 giờ</strong> và gửi qua <strong>${method}</strong>.`;
    document.getElementById('orderForm').reset();
    preview.src = placeholderSVG();
    afterPaid.style.display='none';
    confirmNote.style.display='block';
    triggerFireworks();
  }catch(err){ 
    console.error(err); 
    orderResult.style.color='#b91c1c'; 
    orderResult.textContent = 'Gửi đơn thất bại: '+(err.message || 'Lỗi không xác định. Vui lòng kiểm tra Console (F12) để xem lỗi CORS/File quá lớn.'); 
  }
  btnSubmitOrder.disabled = false;
});

// Simple fireworks effect
const canvas = document.getElementById('fireworks');
const ctx = canvas.getContext('2d');
let W = canvas.width = window.innerWidth; let H = canvas.height = window.innerHeight; window.addEventListener('resize', ()=>{ W=canvas.width=window.innerWidth; H=canvas.height=window.innerHeight; });
let particles = [];
function triggerFireworks(){
  for(let i=0;i<8;i++){
    const x = Math.random()*W*0.8 + W*0.1;
    const y = Math.random()*H*0.6 + H*0.1;
    createExplosion(x,y);
  }
  let t=0; const anim = setInterval(()=>{ update(); draw(); t+=100; if(t>3200){ clearInterval(anim); particles=[]; ctx.clearRect(0,0,W,H);} }, 1000/60);
}
function createExplosion(x,y){
  const hue = Math.floor(Math.random()*360);
  const count = 40 + Math.floor(Math.random()*40);
  for(let i=0;i<count;i++){
    const angle = Math.random()*Math.PI*2;
    const speed = 2 + Math.random()*5;
    particles.push({ x, y, vx:Math.cos(angle)*speed, vy:Math.sin(angle)*speed, life:40 + Math.random()*40, hue, size:1+Math.random()*3 });
  }
}
function update(){ particles.forEach(p=>{ p.x += p.vx; p.y += p.vy; p.vy += 0.06; p.vx *= 0.99; p.vy *= 0.99; p.life -= 1; }); particles = particles.filter(p=>p.life>0); }
function draw(){ ctx.clearRect(0,0,W,H); particles.forEach(p=>{ ctx.beginPath(); ctx.globalCompositeOperation='lighter'; ctx.fillStyle = `hsla(${p.hue},100%,60%,${Math.max(0, p.life/80)})`; ctx.arc(p.x,p.y,p.size,0,Math.PI*2); ctx.fill(); }); }

// init
preview.src = placeholderSVG();

</script>
</body>
</html>
