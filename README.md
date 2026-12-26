<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <title>Редактор базы Сдам-Продам (локальный)</title>
  <style>
    body { font-family: system-ui, sans-serif; max-width: 900px; margin: 20px auto; padding: 0 16px; background: #f6f7f9; }
    .box { background: #fff; border: 1px solid #dcdfe6; border-radius: 8px; padding: 16px; margin-bottom: 16px; }
    .grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; }
    label { font-size: 12px; color: #555; display: block; }
    input, select, button { width: 100%; padding: 7px; margin-top: 3px; border: 1px solid #ccc; border-radius: 6px; box-sizing: border-box; }
    button { background: #1d4ed8; color: #fff; border: none; font-weight: 600; cursor: pointer; }
    button.green { background: #047857; }
    button.del { background: #dc2626; width: auto; padding: 4px 10px; }
    .item { display: flex; justify-content: space-between; align-items: center; border-bottom: 1px solid #eee; padding: 8px 0; font-size: 13px; }
  </style>
</head>
<body>
  <div class="box">
    <h2 style="margin-top:0;">1. Загрузить текущий файл data.json</h2>
    <input type="file" id="loadFile" accept=".json" />
  </div>

  <div class="box">
    <h2 style="margin-top:0;">2. Добавить новый объект</h2>
    <form id="form" class="grid">
      <label>Раздел
        <select name="type">
          <option value="комнаты">Комнаты</option>
          <option value="квартиры">Квартиры</option>
          <option value="дома">Дома</option>
        </select>
      </label>
      <label>Подраздел
        <select name="action">
          <option value="продать">Продать</option>
          <option value="снять">Снять</option>
        </select>
      </label>
      <label>Район <input name="district" required /></label>
      <label>Адрес (улица, дом) <input name="address" required /></label>
      <label>Цена, ₽ <input type="number" name="price" required /></label>
      <label>Площадь, м² <input type="number" step="0.1" name="area" required /></label>
      <label>Окон <input type="number" name="windows" required /></label>
      <label>Потолки, м <input type="number" step="0.05" name="ceiling" required /></label>
      <label>Санузел
        <select name="bathroom">
          <option value="раздельный">Раздельный</option>
          <option value="совмещенный">Совмещённый</option>
        </select>
      </label>
      <label>Этаж <input name="floor" required placeholder="3 / 5" /></label>
      <label>Телефон <input name="phone" required /></label>
      <div style="display:flex; align-items:end;">
        <button type="submit">Добавить в список</button>
      </div>
    </form>
  </div>

  <div class="box">
    <div style="display:flex; justify-content:space-between; align-items:center;">
      <h2 style="margin:0;">3. Список объектов (<span id="cnt">0</span>)</h2>
      <button type="button" class="green" style="width:auto; padding:8px 16px;" id="saveBtn">Скачать готовый data.json</button>
    </div>
    <div id="list" style="margin-top:12px;"></div>
  </div>

  <script>
    let items = new Array();

    function render() {
      document.getElementById("cnt").textContent = items.length;
      document.getElementById("list").innerHTML = items.map(x => `
        <div class="item">
          <div><b>[${x.type} / ${x.action}]</b> р-н ${x.district}, ${x.address} — ${x.area} м², ${x.price} ₽ (${x.phone})</div>
          <button class="del" onclick="remove(${x.id})">Удалить</button>
        </div>
      `).join("");
    }

    window.remove = (id) => { items = items.filter(x => x.id !== id); render(); };

    document.getElementById("loadFile").addEventListener("change", (e) => {
      const f = e.target.files.item(0);
      if (!f) return;
      const r = new FileReader();
      r.onload = () => {
        try {
          const d = JSON.parse(r.result);
          if (Array.isArray(d)) { items = d; render(); }
        } catch { alert("Неверный формат файла"); }
      };
      r.readAsText(f);
    });

    document.getElementById("form").addEventListener("submit", (e) => {
      e.preventDefault();
      const fd = new FormData(e.target);
      items.unshift({
        id: Date.now(),
        type: fd.get("type"),
        action: fd.get("action"),
        district: fd.get("district").trim(),
        address: fd.get("address").trim(),
        price: Number(fd.get("price")),
        area: Number(fd.get("area")),
        windows: Number(fd.get("windows")),
        ceiling: Number(fd.get("ceiling")),
        bathroom: fd.get("bathroom"),
        floor: fd.get("floor").trim(),
        phone: fd.get("phone").trim()
      });
      e.target.reset();
      render();
    });

    document.getElementById("saveBtn").addEventListener("click", () => {
      const blob = new Blob([JSON.stringify(items, null, 2)], { type: "application/json" });
      const a = document.createElement("a");
      a.href = URL.createObjectURL(blob);
      a.download = "data.json";
      a.click();
    });
  </script>
</body>
</html>
