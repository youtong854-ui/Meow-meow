<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>夏映段心</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Noto+Serif+TC:wght@400;600&family=Noto+Sans+TC:wght@300;400&family=Russo+One&display=swap" rel="stylesheet">
<style>
/* 俄式軍檔：炭綠底、卡其與軍綠為主，金色只給名字與重點，藍白條紋取自海軍衫 */
:root {
  --bg: #10130e;
  --ink: #dcdfd0;
  --mute: #8f967f;
  --line: #2a3023;
  --gold: #d6b25e;
  --blue: #7d9be0;
  --olive: #95a173;
  --red: #b0443a;
  --serif: "Noto Serif TC", "Songti TC", "PMingLiU", serif;
  --sans: "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif;
  --stencil: "Russo One", "Arial Narrow", sans-serif;
  color-scheme: dark;
}
*, *::before, *::after { box-sizing: border-box; }
html { background: var(--bg); }
body {
  margin: 0;
  position: relative;
  color: var(--ink);
  font-family: var(--serif);
  font-weight: 400;
  font-size: clamp(.8rem, 3.85vw, 1rem);
  line-height: 1.9;
  letter-spacing: .02em;
  -webkit-text-size-adjust: 100%;
  overflow-x: hidden;
}
p, li span, .v, .cap { text-wrap: balance; }
p.flow { text-wrap: pretty; }
main { max-width: 34rem; margin: 0 auto; padding: 4rem 1.5rem 5rem; }
h1, h2 { font-family: var(--serif); text-wrap: balance; margin: 0; }
p { margin: 0 0 1.1em; }
.ru {
  font-family: var(--stencil);
  letter-spacing: .22em;
  font-size: .68rem;
  font-weight: 400;
  text-transform: uppercase;
}
.sep {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 1rem;
  color: var(--gold);
  margin: 2.8rem 0;
  font-size: 1rem;
  letter-spacing: .3em;
  white-space: nowrap;
}
.sep::before, .sep::after {
  content: "";
  flex: 1;
  height: 1px;
  background: linear-gradient(to right, transparent, var(--line));
}
.sep::after { background: linear-gradient(to left, transparent, var(--line)); }
.strip {
  height: 12px;
  width: 5.5rem;
  margin: 1.4rem auto 0;
  background: repeating-linear-gradient(to bottom, #e7eaee 0 2px, #4a78c8 2px 4px);
  opacity: .9;
}

/* 背景：炭綠上疊三層，左上冷藍、右側金光、左下軍綠，再加卡其色等高線與細格點 */
.snow { position: fixed; inset: 0; width: 100%; height: 100%; z-index: -1; pointer-events: none; }
.backdrop {
  position: fixed;
  inset: 0;
  z-index: -1;
  pointer-events: none;
  background:
    radial-gradient(ellipse 80% 45% at 10% 0%, rgba(80,115,210,.18), transparent 70%),
    radial-gradient(ellipse 60% 40% at 100% 40%, rgba(214,178,94,.08), transparent 70%),
    radial-gradient(ellipse 85% 55% at 0% 100%, rgba(110,128,80,.30), transparent 70%),
    url("data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' width='640' height='640' fill='none' stroke='rgb(170,180,130)' stroke-opacity='.14' stroke-width='1'><ellipse cx='180' cy='190' rx='140' ry='95' transform='rotate(-20 180 190)'/><ellipse cx='180' cy='190' rx='118' ry='80' transform='rotate(-20 180 190)'/><ellipse cx='180' cy='190' rx='96' ry='65' transform='rotate(-20 180 190)'/><ellipse cx='180' cy='190' rx='74' ry='50' transform='rotate(-20 180 190)'/><ellipse cx='180' cy='190' rx='52' ry='35' transform='rotate(-20 180 190)'/><ellipse cx='180' cy='190' rx='30' ry='20' transform='rotate(-20 180 190)'/><ellipse cx='470' cy='440' rx='130' ry='78' transform='rotate(28 470 440)'/><ellipse cx='470' cy='440' rx='108' ry='65' transform='rotate(28 470 440)'/><ellipse cx='470' cy='440' rx='86' ry='52' transform='rotate(28 470 440)'/><ellipse cx='470' cy='440' rx='64' ry='38' transform='rotate(28 470 440)'/><ellipse cx='470' cy='440' rx='42' ry='25' transform='rotate(28 470 440)'/></svg>") 0 0/640px 640px,
    radial-gradient(rgba(220,223,208,.08) 1px, transparent 1.2px) 0 0/28px 28px;
}

header { text-align: center; }
header .file {
  color: var(--olive);
  margin: 0 0 1rem;
  display: inline-block;
  border: 1px solid rgba(149,161,115,.5);
  padding: .15rem .7rem .15rem .9rem;
  line-height: 1.7;
}
header h1 { font-weight: 600; font-size: 2.1rem; letter-spacing: .3em; color: var(--gold); padding-left: .3em; }
header .persona { display: inline-flex; gap: .6rem; align-items: center; margin-top: 1.2rem; font-size: .85rem; color: var(--mute); }
header .dot { width: .55rem; height: .55rem; border-radius: 50%; display: inline-block; }
header .b { background: var(--blue); }
header .g { background: var(--gold); }

/* 名字下的照片：壓低飽和、四周淡出，融進夜色 */
.photo {
  position: relative;
  margin: 1.6rem auto 0;
  width: 100%;
  max-width: 26rem;
  aspect-ratio: 16/9;
  overflow: hidden;
  border-radius: 2px;
  -webkit-mask-image: linear-gradient(to bottom, transparent, #000 24%, #000 64%, transparent), linear-gradient(to right, transparent, #000 14%, #000 86%, transparent);
  -webkit-mask-composite: source-in;
  mask-image: linear-gradient(to bottom, transparent, #000 24%, #000 64%, transparent), linear-gradient(to right, transparent, #000 14%, #000 86%, transparent);
  mask-composite: intersect;
}
.photo img { display: block; width: 100%; height: 100%; object-fit: cover; filter: saturate(.8) brightness(.88) contrast(1.02); }
.photo::after { content: ""; position: absolute; inset: 0; pointer-events: none; background: rgba(30,50,110,.16); }

section h2 {
  font-weight: 400;
  font-size: 1.15em;
  letter-spacing: .25em;
  color: var(--gold);
  margin-bottom: 1rem;
  display: flex;
  align-items: center;
  gap: .7rem;
}
section h2::before {
  content: "";
  width: .5rem;
  height: .5rem;
  background: var(--olive);
  transform: rotate(45deg);
  flex: 0 0 auto;
}
section h2 .ru { margin-left: auto; color: var(--olive); opacity: .85; letter-spacing: .16em; text-align: right; }
section h2 .ru.alert { color: var(--red); opacity: 1; }

.rules { list-style: none; margin: 0; padding: 0; border-top: 1px solid rgba(149,161,115,.3); }
.rules li { display: flex; gap: 1rem; padding: .9rem 0; border-bottom: 1px solid rgba(149,161,115,.3); }
.rules .k { flex: 0 0 4.4em; font-family: var(--serif); color: var(--olive); font-size: .92em; }
.rules .v { flex: 1; min-width: 0; }
.rules .hot { color: var(--gold); }

/* 夾進檔案裡的照片：細框、微歪、四角壓膠帶 */
.pin {
  position: relative;
  margin: 2.4rem .4rem 2rem;
  padding: .45rem;
  background: rgba(220,223,208,.07);
  border: 1px solid rgba(149,161,115,.4);
  transform: rotate(-.8deg);
}
.pin img { display: block; width: 100%; height: auto; filter: saturate(.78) brightness(.9) contrast(1.03); }
.pin::before, .pin::after {
  content: "";
  position: absolute;
  top: -.55rem;
  width: 3.2rem;
  height: 1.1rem;
  background: rgba(149,161,115,.38);
}
.pin::before { left: -.8rem; transform: rotate(-24deg); }
.pin::after { right: -.8rem; transform: rotate(24deg); }

.love p { margin: 0 0 .35em; }
.love .gap { margin-top: 1.1rem; }
.love .em { color: var(--gold); }

/* 畫廊：橫向滑動的相片列，左滑看更多；點一下放大 */
.gal {
  display: flex;
  gap: 1.1rem;
  margin: 0 -1.5rem;
  padding: .9rem 1.5rem .7rem;
  list-style: none;
  overflow-x: auto;
  scroll-snap-type: x mandatory;
  scroll-padding: 0 1.5rem;
  -webkit-overflow-scrolling: touch;
  scrollbar-width: none;
}
.gal::-webkit-scrollbar { display: none; }
.gal:focus-visible { outline: 2px solid var(--gold); outline-offset: -2px; }
.gal li { flex: 0 0 82%; min-width: 0; scroll-snap-align: start; }
.gnav {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  margin-top: .4rem;
  color: var(--mute);
  font-size: .8rem;
  letter-spacing: .2em;
}
.gnav div { display: flex; gap: .5rem; }
.gnav button {
  width: 2.4rem;
  height: 2.4rem;
  background: rgba(110,128,80,.12);
  border: 1px solid rgba(149,161,115,.45);
  color: var(--gold);
  font: inherit;
  font-size: 1.1rem;
  line-height: 1;
  cursor: pointer;
}
.gnav button:focus-visible { outline: 2px solid var(--gold); outline-offset: 2px; }
.frame {
  position: relative;
  display: block;
  width: 100%;
  padding: .35rem;
  background: rgba(220,223,208,.07);
  border: 1px solid rgba(149,161,115,.4);
  cursor: zoom-in;
  font: inherit;
  color: inherit;
  text-align: left;
}
.frame:focus-visible { outline: 2px solid var(--gold); outline-offset: 3px; }
.frame .ph { display: block; aspect-ratio: 4/3; overflow: hidden; }
.frame img { display: block; width: 100%; height: 100%; object-fit: cover; filter: saturate(.8) brightness(.9) contrast(1.03); }
.frame::before {
  content: "";
  position: absolute;
  top: -.45rem;
  left: 50%;
  width: 2.6rem;
  height: .9rem;
  margin-left: -1.3rem;
  background: rgba(149,161,115,.38);
  transform: rotate(-3deg);
}
.cap { margin: .5rem .15rem 0; font-size: .78rem; line-height: 1.6; color: var(--mute); }
.slot {
  aspect-ratio: 4/3;
  border: 1px dashed rgba(149,161,115,.4);
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--mute);
  font-size: .8rem;
  letter-spacing: .3em;
  background: rgba(110,128,80,.06);
}

.lb {
  position: fixed;
  inset: 0;
  z-index: 20;
  background: rgba(8,10,6,.92);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 1.2rem;
  gap: .8rem;
}
.lb[hidden] { display: none; }
.lb img { max-width: 100%; max-height: 78vh; object-fit: contain; }
.lb p { margin: 0; color: var(--mute); font-size: .85rem; text-align: center; }
.lb button {
  position: absolute;
  top: .8rem;
  right: .8rem;
  background: none;
  border: 1px solid rgba(149,161,115,.5);
  color: var(--ink);
  font: inherit;
  font-size: .85rem;
  padding: .3rem .8rem;
  cursor: pointer;
}

.list { list-style: none; margin: 0; padding: 0; }
.list li { display: flex; gap: .6rem; padding: .3rem 0; }
.list li::before { content: "⌇"; color: var(--gold); flex: 0 0 auto; }
.list li span { min-width: 0; }
.list .quiet { color: var(--mute); }

.panel { background: rgba(110,128,80,.13); border: 1px solid rgba(149,161,115,.3); padding: 1rem 1rem .4rem; border-radius: 2px; }
.panel .rules { border-top: 1px solid rgba(149,161,115,.3); }
.panel .rules li:last-child { border-bottom: 0; }
.panel .rules .k { flex: 0 0 5em; }

.note {
  border-left: 2px solid var(--red);
  padding: .6rem 0 .4rem 1.2rem;
  background: linear-gradient(to right, rgba(176,68,58,.12), transparent 80%);
}
.note .big { font-family: var(--serif); font-size: 1.5rem; color: var(--gold); letter-spacing: .2em; margin: 0 0 .4rem; }
.note p { margin: 0 0 .5rem; }
.note .like { color: var(--mute); margin: 0; }

@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation: none !important; transition: none !important; }
}
</style>
</head>
<body>
<div class="backdrop" aria-hidden="true"></div>
<canvas id="snow" class="snow" aria-hidden="true"></canvas>

<main>
  <header>
    <p class="file ru">Личное дело</p>
    <h1>夏映段心</h1>
    <figure class="photo">
      <img src="data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD/2wBDAAcFBQYFBAcGBgYIBwcICxILCwoKCxYPEA0SGhYbGhkWGRgcICgiHB4mHhgZIzAkJiorLS4tGyIyNTEsNSgsLSz/2wBDAQcICAsJCxULCxUsHRkdLCwsLCwsLCwsLCwsLCwsLCwsLCwsLCwsLCwsLCwsLCwsLCwsLCwsLCwsLCwsLCwsLCz/wAARCAH7A4QDASIAAhEBAxEB/8QAHAAAAgMBAQEBAAAAAAAAAAAAAgMBBAUABgcI/8QAQhAAAQQBAwMDAwMDAQYEBQQDAQACAxEhBBIxBUFREyJhBjJxFIGRI0KhUgcVM2KxwSRy0eEWFzRD8FOCkqJEVPH/xAAYAQEBAQEBAAAAAAAAAAAAAAAAAQIDBP/EAB4RAQEBAQEBAQEBAQEAAAAAAAABEQISMSEDQRNR/9oADAMBAAIRAxEAPwCrJ0J8jQ4M934WRqdJJBIWuaW14C+qM0bWz7S3JXm/qfpnpudI0DhSVrHz/WACIbSbJz8q30bSl5StXGKNiqW39MQtle0E3haRdb0/dHRYK/C8r9S6ERuuOJrR8BfSZ9MWuaBgBea+qdGWaTc2hfNpKr5m6D5pAYg+IihYV2dtgnPCXp2jcQqzGQ+Pa4+0Y+EUbSQTdDilpz6Rosg89lRc3a7bRpClsO1xAObVjbYu6P8A1S44aeXEXZTZK2tFVRWoykGxxS4tDhkIhRbn/Ciy0WAa+VrGaVqmCOGyFkHd/Z/lbuqb6umFrBlBDRRH8qWLDmWRRKCRhLy4KY31QKs+mHR7qypiqLi5tAkkK3ppASBVUq8mGkI4XBoBo2kRvNAfpzYBNLN1LLYVc0c4czae4XTQgvDawV0zYjEe0tKD+8BWJ4yHu+EqLY5pLhZHyuXxo1rqab47Wlhw3HJ/lG1hAoG/xyluBD/lUHgNtvA7ITltDsj/ALUIaNuFBBa4sBJtKbYcrBO4UBdJNVe4Uga1w2oXOrugjAdfu4Qv33XA8qLojI7u4n8pWbu0QcCao35XbSOeENMZ9oJymbi14dnwgYRQUuzjsqi9p6dI1xFhaMjmlrRxnssrRn3EHi1pmhpw4CyCtyM1EQO+jwh1IDbcGiqUi/WIo4Fo5R/RIHhaxNZg9x8Ku8uznPe0x1mUjdhDI0B2Mfhc7G9QxwAAXOJDeSB8IaC5x9qyaWXuui4/IUsdeCbCWeUTW4JUxqUTpafkFwrhc3UU7DC35QFp3uPcIHm4yQaIrlBd/VOFe482Uf6mveDlZoLiBZIPyMLi51BwPOEGoNWRVEgOGfdyoGrDWBZ5LQASBwoafCYrWj1hc0OFCuPhA/UgOAxZ/hZ+/tlc82BzaYa0HasBtDBUHVA5ICzy07wCfwgsNcRklTEajdSPKYNTYN5WWCSQRwmglMF86ihdu/GEl+sfI2ncDseFTc5wNlqS54u8pir/AOqJYMlo8KW6giOmms9lQDrHx3RtsC0wP9YAEjBHcIjOQfb3yVScQ4+z9x5RNcSc2CqL0epdtoqz+o9obePKzQQGog/AbaC67VUfNJo1LRnsqIPldIBXeh/0TBZdqQOw/PlFHqqZYNLOe9/puz77rjsuD80eEwaX60tdfPZQNXZvgKjuoU0CvnlSCSKdx8Jg0DqgW2Cp/WENDg4lZwNY7Ig/aLq6TBf/AFQebPK4amuCVRL7yDfwua7sT8qYLv6lvdtov1VDmlQa7df+FLyLNJgtHVU7lT+pCo4572oacZ8pgvs1Is5+Uf6oVjtgrNLqIIypY732cJhq+dSADgAn/oljUUCA4Z+VVkeWtoCz3SzLZBJLT4TDavyTgGxhF+pBAsk4VAuvn/K5riTzhMhtaB1V8knslmflrTtFdlTkcA7C6xVJkNp3rbxTvdXlE2bZ9or8KqDtFLjLQU8wWTqT+UH6oFwBwqr5LYa5Sw51p5h+r/6kE1/nhMZqG1QAtZ/Izn8qWihu7p5hrQ9ZpB7n5SzOWjgfuqnqH3WDx2C68WLV8w2rTdUeXohrWxkm63Kg8CsKBWwWLop5htaTdYXH4USagbCe6zmuxYwbUOkcGnKnmG1cOrDq70jGsa7uVnuO1oI5KbG4eE8w2rvruJvspGps1fKpUasEgLgDt/KeYbWj+paGAUL8ojqGFo7lZsj6OweFDNwdk4TzDa0BqGAUQCgdqWtyAqEpO6xwh3ODbtPMNq+NSHAdiuM2eVQD3F13lMLgHAHKeYatPnaeBd8IHakCsYVVxBbnn8oQS77u3CvmH6sO1Ltx2vLR4BXIGxgtBJyuTIbX651uncz+o27Xmeqh833ZXudS0HTEVeOV5TVQAz0cg2ubo+edb0expcArv0k1jpGiyHK59QQExEhtXaxegaj9PqmtAN3ytz4w991GORsG9oul5Lr07ptKWYwvYyS+t06ryQvGdYicS5oBHOVJ9HgNS0tB+VXitsg+VpaxgM4iBGO6phtTfgrrWFqeIDTNc1oJIWNqAd1EZW6XAw1uzXCx9U0ibOMd1FVfWMUTiRfhKjmMpIf+QmTglvtIBruqsJ922uCrGWhHeyxyoLbALhn8qGh1ijhG4EOw4O+PC6RmmSxh0AF1+FjTxEDvj4W25v8A4fdeAqEjQ8XVFOoRm17gayFejO6FuOTSqP8AY9wrhXIBUDXHjkLKqcsdyY8eUOwt4JF/CtBtE7sZ7qS0FuMKYO0jtkmST+Vqklz2OrhYAc6PUCh+9Le00hlZtd2wcLpylUdTA0lxJOR2WSGBrnbSf3XpNTA5jC4URSxJYwCS4crPXKwEZvHH4RSsAo2SoZEW/wByKTIAOFlSS510AKRtJAyKvuUpziySqtMa8nFZ/wAKCYwR3/ddKwOBLiaTfTAG4OGewS3U62lUKgbtugCpeb+5EwHeKNKJW+SshTCHDhNfRFUeaSADGL5HwntcXAcDugFgtxHYcJojBF2VLGWTWbUvb6fe7VwHp8TVeCtaMf09oPJWLC7+uG/5W20FrQb7LpyzSn72zgDNqzJDuiNZNKq5xdKHXVK4ZQ6F1Yx3W/8AEYssbmzGmD+Ut7Q4XdEdk2YH1b3NSngA2Hj5wuNbJdjKhp3g+Ajkbi7sJbHUSNpWQAaCSb4KZHVEJO07z3PPhMZIHY7+Eac7Lifm0JNOP/RMcLFCkk4cooHMt2CQocTVAJwIrhD3raUCQC1wBNlNDOCSuLRdkZUtyfBQG1vtuiiHFUFIcGiiAT5Uj3eUQBbbrzfYJRBE24jJ7KwQAcZ/7IC3dzYIPKAWtAJNnCYME3woDc5zandyDkHx2QTMwDhxVYi00gjvakRFxq8opIFZHIU2SadgfCbQAquO6WTY/dAO2jbVIcQcgflQMCi4D8qWts54/CAwQfKJrcg/KEUw3XHZN3C7qkBOGf8A8yicQHADKWRZrGf8rgHg2QSghwp9jPm1zQCcAn5UPtxxhNZvDRVUggwkkHaVJZtA/wCyYLq8rnP7YQJ9hPJtSMGiaROcCMNyl5LsoCLQODSksGBZyluJBrlNDS6u1IBrZVdl261J9xrhRXa0AkU21ABdXZG8e2uUscjF0gOhdWVOzijuPgqHDcLDhj4QhxGQUByMeDu4Qhof9wv5Uve66JwpBo0B+6DtvuIBwutrQiq21wQlH3OI218oO2782hp38KQWAkZRNA2VefKAD7qI4/yuDcE4/CHLL283hQbLrOcdkHA3YIRCMVdlQGuuvKY4eny6ycX3RNCACop1VSjft7IgXnhBxAo2Kx54XEUwV7R5UEf6RkKaG2ne78IADSRR7qSQ0cWDkKQKPP4S5HUBXH/RFSKrt5UABwIJpDi+cqBYQQ9xd7QOE2IkfdhAG7c3aa0e2ygYTgEY+EWHH2/2oD2b/lH9l7ebRCnAuPClrSWlvcqTYzamIlxyaCCNp27e7cpbvtLTz8JjyWuIBsFAyrIGPygWQdppEw2Ru5RnbtNn/CWeceaRXGi4nwpdQog2UIbd+4C1zWln3GwgKy7JwuUOrcaK5B+0dS5rI9huyF5vX7YnlzyRS29U9xkDg7hed61LvscnyFydHlusTXE8BwNhYfTIRl4++1d6tG4h1A/KPoEAkwVqMPQdK1G5gjkJvilY6r09kkG5reQs2FrtJ1HNgXj5XpTIybRi64Uivi/WYhpuoH4VCOpJcHPytz6uiDddIW8HghY+jY0yg1xyuzF+ny6b0o955PhZWqIbkiifC9NJ6L4QNwulgdRjDH2P4UVg6mWnUELK3Bw4KjVN95PdBA8h4BCsYrTjJaQ5HtA+wgk82gY8OaAKtPivcMNxkrpGKJwrT7O6zi4Bx8BabwAC9Zrg3c4Ba6RU1AALndim6VwLAQSQeyJ8Yc2vCTG4RybeAFho6aMh9tNikhsgDqIK0mMbJEc5VV8IYSaQU5XDcC0OBBtXNLMWEEWAeM2q8hL6YG06+UxlNxx4Hx4SK32H1oqq8LJ6lpyxpcBgKzo9YWO2t91ivwrOqi9SIZBtdL+xn4wmjcLCVLbcD2pzWlrqrFoNSaIwuTSrGA82BX5THgsIqqKiAF4qjVlOfEGEC7vKYrmtLiGi7KXI3aSCRYT/AGtcDZH4StSC6ttEd6SiG0S2kEwIcojaQ/HATnNsWVkVWZNEjamEhuRx8LmNcOQF1AfbygZC/Iq7PlOkA2A5SYaLsnKdqGgRh2FoBAz/AMQ1/IW273Qgt4WNp3FxBHI7rWc4DTYwtcs0ENOdatSRkad2BlvlUNM73EHC0JJW+iM9lqfEYGoaWyZQvhDhYKdq2732TSDc0N5XKtlxUXbT2RSxhhLqwfCWDTjSmUvfENoo91kVZSdw25+EIBY7dwPCY3AyM/KJrQ+y/wBoCNBD/dnwoI3OUOLmk+3CgSe6jhRRgc8YU7xXyhaBuPuU0gktsKAKdXdd7vC4H3AoJFuemi+BSVRaN1It7TxlEERj57XanbgGgpHuIN2AjdTvP7IpTvtOChaLHH/ZMppByceeyhwc0XeERAB7hFuDTuF3VIPOBjnKmgRhFA4cVWUstLn4/wAp9XX4QOG1p7G0AgC6IF/hRTf7Sb+VwsAk8oqA4QQGncAQmNBqjyhZbjjlHXkfugizuHwnHee7f5SXGxX+VG0+bQNIrnlc0uvFUoaXcbeFJNGu/hAwOJwhc2iua4bbvK7LuEAgUcqSO4UtHuO7ARFt8cIEkWQiI290RYQeELxfZBBcKu0e4hgIaFDmk06yPilxvblAtzi6sVahttsHKkg2K48Ka92GkIO2kDnlC2N57JwAbzlGctoHCBVAtF/upFNwOSocd3xS4/cPwgh4dnIz8oKkrNfymPbZq132CigWBT6oKX3d4C6rNjKlzXbbIQIaQ153d/CK92G82u9M2CWmlIoORA+4HNgKTuIzSP1duA20stt13nwiOIB5UtFd1xaRQpc0UcZRUjBNG1Bw4hEQTeP45S3H3mrpBzrSyLOb+AjOUBu/aLKKEENdX+VO4XZU8jIoqCMZQS02fhNabG0cpANcKzE2hZ5QMkIABAyFDQXUe3dDJIa4UQuJ+EQRHuzwocdtFoNd1J5QusNsED48oIyckEA+UFgmrr9kQ9Qi3m/P5UcG21fyiudRFAOPz2QZBAH9xv8AZFvO8bj/ABwuDba3GQCEBNaAgeC7Ha0W4XV5SySCiJdt3HlcuDsC8rkV+yNZH7C0ml53qOmft3k4C9PM9jmkEZ8rA6tJce1nuXJt4zqb2bHKfpghzi3i1V6oSHSNLeU36bcWncBVAi1qI2OqaRwcZG+2uPlDoNbIQY3O+FrzRB+hLzyAsrTwem10u3uoPFfVumcNTk0svpGnEspbyVtfWOoik1A/P/ZZf09jXB3ldp8Y/wBN1cPoFwqqWFryXm/2XsuuQs57leb12mqAv8KK8lqBcpPlJbiQJ+ppshB5CqCQl9HhGK1tO0FhKYx9We5SdI7cQB9oCYG3JS6xjpb50xKzN49R2FrtF6YtWO5uFuoc2MHPkKpJDTrr96/wrMT6OeE2WMGN0ov/ALLKqjZzFVCq7eFahc3UA4yFRe7cLx+ybppvRN+VBMkQEppt4Sdnpuy2vBWixu9pd/qtU547cW8VWUUjTagxzn8r0GnkE0OQvM/8OS+SFraDVupWVKVrYfRn/wCVJmHqRbgBQ4WxqYvWi3NH/wDVZssHso8pYRS0w2vNo3RlzieEzTxVIT8pbvvd2zzay2VIC0tUOJ7X+ymU00dvhQCTHjm1BAADgMZ88oibNeF39v8Azdlzar3coO3jwgDRlMP9qVI4N9o4WQ2FoMhpM1Tfag0dWa4Ragf91oTpRubgdwtN4AiF4VLRHbJGn6t24t+FqM1EA9yszgCECwCq8J9wP/uu15w0V+3/ALohMrBJGB3pVnMoWVah/qDaq2qd/TLfOFmtkOzgYXYbGLPKi6YM3hRXqsquFgDI0NYCM5XMsxixzajdZ2+Ebq2Zv2+EaARuuxSB8eSRzaZFJ6hrP7lE9v8AUaoEUPUBPZET8qduT+Sh2bUAt3HzXxwj20P/AEXAott5v8N+UKljS4f3UpewNFC/3XMwauz3XZO6vCIln2/+9KQfdj/qubuH8KQA413RXMbtdnI8ItpbbnZb4TGRA4ul6Lo30lrurtDgz0ovJ7hZtbnOvNCP1OP7gEXoOaawvqvT/wDZxoI/+MZJQPPttbDfobo9UNA3H/Mse2/+VfEjEWuIrhd6Aeb2gn8r7LN/s96TJOWCGVgf/a04Crv/ANmvT7IiL2dsiyns/wCVfITpqH21aEwAAr6tL/szibga0t8W1VT/ALMJXvpmvFHy1PaX+dj5iItguv8ACaItzCabdeF9Jd/su1RYQ3WxEjsUv/5Ya1nGqgscZKvo8V85bFWCCf2Tf09divoP/wAuOp//AOzpv5QH/Zr1T/Xpv/5p7TxXz5rCHHBUlj7BDRVr3f8A8ueqBx/rQn/96GT/AGedVHaM/Np7PFeFaDttzc/ClpycVheuk+g+rRHb6Id3sFLP0b1aP/8AxSb8ZT0eK8pW4kfhE0UV6pv0X1d3Gkd/Ck/RHWTgaUp6PFeWLaKEtL+AAva6f/Z71aQe6IMP5VyP/Zn1A/8AEmhano8V4Ixg47BcWt2jC+kRf7M3htu10Y+KSJv9m/u9uq/hT2v/AD6fOHQEusClzNO48g/wvo4/2cyBoHrBw891Zh/2eZG9z3BPa/8AOvmYg8prdNfZfXdP9AaRlF0O4/IWjH9LaLTts9L9SvhS9tT+T4e7S2eD+aQDSnsbwvup6N0wHa7pYa08WMKrqPpD6f1YNROikP8Ao7JOy/yfEfTAkQFuTV8r6J1r/Z5PpI/W0TvXb/leJ1WjdBMYje4cg9itTrXLrmxnnxWfKGSxF82nvaWDYasZwkE4vzldGQtfbM9lAZZKlo5QkfNBESW5/wDRcWkyY3KAPYfdaNnZERj+/kJYdSc8JHt2uRRF24WDhLcc7hwlbv7PKMNO34QdYeMNtRW117S1cCGuoJ497fwilZ31WCLUOFkhEBtdagi+9IB2VnhNY+1D/uAq0Qb/AGojpOFzbLRuFj/p4XOw0KXSVQQSWkn7rUFhpS4hwa7uujJJdflES/EbR8pBPu92E+Qe28YykO/qigCc9+UVFm/bRTW1WeUke2StqNFQS4P4FKdwJyFErHIA4AZ3Wgl2HGhS5cGFwuznyuQfsXqUod7W4/CqHQl2nLimem+ec5PKvaoCHQkHmlzdHzjrMIErgG3Sq9HeGalouvilodU2l7rFknlZWksastHYrUYr12pka3QnJ/ZM0sbZNERt5HhZU8rnOjZuO3uvS9OhYNK2vCzWo+U/V+gdFPuIWT0Bpj1ZI4+V7P8A2gQtawENo/leF0ep9CYuPfFrtPjn/rc1kv6jUtbnaPKy+tyiPSENIA7j/onDVb3Eg+4d1h9a1DZT7s0FFrC1TGvj3Dus0WwkELQc8SE0cNwFUdG5pO4n91WF7pziaHlXXjbrABwMql07kBXZQd4K6csdLkLx+nesac7nYwtyKIfpH47LDfiVdOkjmh1HPZaLWF+naLFeFnEX+5WlpATQu1JFZk8QFBooKvu9GWz+wK2tZpDdhuKWPqYqskZHfws2JKt6LUgudfjhHLH6hLgseCZ0byd1Y5K0tNqS/wBpksH4WWyHx0SuidtVqaNhyDVqs6Kn1aDW0moGGeoSCj1elLoy9psE3ayoJ/SmDbwvRaVzNRAGOIIpdJ+sX8Yo9thUHAGUlbWu0ToB7R+4WTJHRvb+6xYsVJXO3jCJpO/twhdZePccJoquMngrDZL6B7fsUYdtcLyDwoe32/IQZvd3wqHEObi/n90t2DR7qWO3fc0HKBwL3qC5o20047oZHf1D4tOiHp6cXzWVXDjss/6uVYL2jj3vDzjapmt7yQMBMhIbp7HJ5SpJSDQOCtMphsSgEWkdRsgDbX7q1p6cbdlZ2ukt5F8cKKPSy7G13StQN3uQ6Z24Fx5H+U11uh+0LKqhFt2DnlG0uIBBFWgcHB18FQ0U0Yysji4XgKcVYOV1Wz5UMrdxxyjSGGn3wmF1tKB4Ak3VhSC0ji1Ap4LDbSTakg+qfyUZbYNYQAkG3GygJjW3z/COgDj+Slt95wKRgOvaScfCDiadmsogDZA7YK4R27jhWGN2C9oNn9ym4FxxF+6zVDCtafQyz0xkZe8mhQW/0b6P1nVmiQs9KDkuPJ/C9307oGh6TEGaeJr5KzIefwuXXTtz/PXn+g/SY0u2fXgPcPc1lcFe56fD/SFxbXtw2sBV9PpvWkAA9t0Qt7S6MhoFcYXC9a9fHEjoQ4/P5UgO3Hc6h+FpR6L2WBzwmzaMlu0iyQKUb1jDb65NF3gp7pMbWtK0WaIsFBgNclSdKHOpotVNZTI3uJL/ANk9sNji1ot0G3kA2nN0bRyAFWLWT+nvFIjp90lgDjwtdujbeBlENDXZMTWN+l+B/CEaU/6R/C2f0vu4UjTj/SEw1it0Fuuhz4XO0Yaac018LabpySe2VJ0xAHc+UymsL9EHuIaCG13UM0Dhg3XZb7tIXZ4wuGnA7cJiawR059EW4Z7Lh0115c/+VvjTgngKHQBvZMNYQ6W5pvc7+UX+7AfK2wwEcKWsv5RdYrejgpzekwty5tn8LWbCS09i7hNdFtbRN0oayRpI2YDBX4RiJn+kDsrsjKbhKLeLFo0WIwBwMIwAcHHdSyJznYwj/TOZd58IKskDHg7wKHws3UdMYHF8TqJWtK11cKm9jwbc2woMJ5fA/bICT/hYf1B9N6HrWnMlNh1HaUACz4XsX6duoBdIA4eCsvUaB2mcZGC77Ky4zeZXxXrH01r+kyOE0Rc0GrAu1hzQmN1OZXGF9+dHBqojHO1r92C0heS6v/s5glc6bQzem852H7V2nbz9fzfJQxznEDHuQbHYJPwvQdV6Bq+myOE8LmUcOaMFY79O6hWP8LrOnK84U1qI0Gnso2OYcuKBxJdRNE9lURj/APUSHfen0G8i0nbfu7+EAU0n5XHBq0XpjaXAd0UcNykkYQA0C8jKaQQAisNJsAjhDvaRgZHKIA3mlwYHAWaRO9gxm1AIdQLUHWRR78JrA7yEMdF+UW33OA4QAT778cDyicxpN7rvsocPta37hyuLrft5CIhruWkUAEcbm7Ri7QBttwMeETWlooAUiIlogVfP8oQKz3CN59mc0gq2g38ooXn2F3c4xwujG5triWvsgV5RNIaMYRoNlC9dm7vC7e3Ic20HM+0crlIc0DilyD9maTRua/1Cf2SOrShsRbmqWu1w2GhwF5/qMnqz7TkZXN0eM6vG8sL2DueViaDUbNVTqsr1XWKbpTisGl4lr/8AxJIHdajFenglGo1jGjIBXttLEWaVtAcLxP0/F/X3uXs/XPpNa38LNaj519fSb5PToYXgWk+iQRx3X0f63gDS57sELwUUHqteOO67c/HO/XaRwMTj3KwuqkmRwuwtB0rtO57CfaFkalwdM7KhWdEDbwe5TJANqKSmkUOUBIcCPCrJ+gJbOPGVoOaSSHYA4WdoyS8YyteRnqBp48rtwx0vwgHSH5Bx58LzUjv/ABO1ekjft019xdLzUza1gcDfwtdpFhzWObV0Vb0kgj25s/KpMkeXUQAE1rbfu3VXwsxa2X1MwfjssnV6YMe6gVo6R9AXlOn0wk9x7/C3ZsY/143UREOJAI/CLTSPjew3YPlamu0oF7ReVlutpqsBcbHWLsxJYHDn4VcyOIvurEZ3wgKo/wBktFFc4gC79y1elanhrisdzd3uuv8A0R6bUCOQZqlqXEsevlkErA1zbaOCsXXQtALgCK+U6DWNlbt8DsVM8O6Ghm8rVus/GPsYWuKGNm73dgpljkhNEWDhFE8VsI22ueNQsgHcUgnNKw8AAgG7SNnusGx3UUDQQ3F2rEDLmHcfCULEtBtq9po2xtc+6JQdPNGxm0g/ykQsdM4CjX5XStL5LNOF4T4SQwH7KVRaf7Ig0ClUe4ucnueXNybVdoBmaLzaqLcVxwFxCx9S71J3/wCkBbmqkbBpiBmx3Xn5DuJG7vfCzVhsDqpWoxuaKDtt1ys+OQg1XZaOj3GiTWbWYqq4EOIPFoTXZWdQze4hqqj2EtdyEohpp2Vz7BvypLQ94IdSZLGCxuT7fjlRopjicGkxvmgkjDtyYJsVWDwVFcTbs8IHxg8FOEN58ro47IFA5TcCGNcDkfwnxxF7rBAHyr2i6XPqZRHGxz3E1gL1nSfoSaQsm1h9Jg/taLKx6anNry2h6VqNbP6emiMp712XvugfQrIg2fVuD5LB2dgvUdO6JpdDG1kEIZ81lbEEG0gHj8Ln107c/wA8/VJmnZFH6TTtDRho4CUYnBxtassNA7e/ArhA3TlzQCMn/C42vRzAaHT+mPaCbW7pImllmx5VTSxOY8CrpXYabbXdz2Uja7GKaB4KcBfzVpQdslA7EUCnBzTwb8rbFSITtFIm6ezxSlrxxaY11HlaY13ohvNlGxgJqkwObtJJtEHMBOEZqPRbV0h2AFN9QVSglvNohXp5ulDdOe+E4PaUQt5FkZF8qiu6ANHK5kYLayQPhPLW1nK5oaGmiQfFoaQGFxrshdELz/1Ty3aQb5QkU6iclBXMYHFpbmmlaqyUDmWaCCuGIm1uophFYpLe0A3ZTFGHf3dwoP2gk8qK2tyaQutrLN12tZommub3pAW5wFIc3Z7TaEONGlGtMYawe/hOYARnICrsB5NlNaQbAcbPwhonxtdwFTnhB7FXgdrb8JTzv4UNY82nLWkttJANbXAFaz20KoFUpm+60bjK1fTGvPqtaWu+MLOcySE+nO0kXdgr0TnOuqoBDNHFMza5ov4VSvOzRafVRGOaFs0bsUW3S8P9RfQIBfN02Q7PuMTu34X0LUaCSN3qQkkN5CridrfbKM/KsuOfXOvgGo0s2mmdFPA4PaeB3VV8YFU2QH5C+7dW6BoOrRuL4wxx4ewZXznr30VrumOfKxpkhIsG7pduenC8Y8W4FhAOUtoJPuG1XZdPI2YNcw47qtJ91OW9c8wOKoIwaCWLacBFuJ7UqAc3c/F34RNYS84ApQ520g1aMk4IwiAy1xGCpLjswBlC/wC/zhQHUQCMIGiPYA4Gx5QhztzjhS0m7cbCI4aR5QC0APLjyVzRbjg44Uc/zShnLiax8IgnOEYyOV2/Au8+EG63NBaMoy1pNE1WMIIc8FpAHPwluA2irxyiaLN5ApQQBZJNIpbWng4JyETPBRF1yAACuQfhC8UC4fwiuJ/p9v5QfPjlSfsPF14XUABn8/KAvyAuUB9Di1yD9ryEs093R7rzGv1LGSk3lbHU5zFBW7NLzEjJdVe3JtcnRl9Z1HqxkB3BJXk2M3aoCwMr0XVAY3Bhdnil5+izWDC3Ga9n06P09OHChhb2hDntFrzvTZQ6Fjd17sL1+hgIgBAWb9WPBf7QC7bS8DBMI3mxYIpfQfr5tuI7r5rLuY/IXbn4536p9UO6aTbgd1gyy7ZS4nB7Lb17xtcScleb1Bt1Xm0Kvup0YIzhVg4iUilYgH9Ac/sVWkjeZCWk0PlGVvTU2Rrv8LZc4CNtNNuWPpSHVjvytp7f6bHDsu38/wBY6ESWaei05XnS69RZPC3tQ8iMC1iMi/rkutyvf1mGOaHDBItTE97GloIwh1DhG3wlQvJs3k4pYlbaml1HuF5/C3Yg2WKgRZXlWFzaoYHytbQaz3gE4HK689OdhmqhprrFn4Xn9Xp3Mt22gvWysbJGS1xAPcLJ1elLm1Yd+QnU1ZWPojbtpVfWtIndXZPex2nnqqs9keri3sDmjPdcsb1UYLbR/H7JUjBGS45s9kbbDgCMk0onaS2hVrLR0Em1lglt4taMOu3MDTgj/KxwNjaJyujndvqu6upjbmaJox5CyZ2ujfwnt1Dm7SXWmvfHO279yCiHHaT/AIRENa4NJwcprmta4Aix4Sw9rGmxtPbuopkcbWybjkJ8skYjLQCCqjXl/wBufygkkLSWVfyqI3W8s4I7q3GwiL3P3C1Vghs7jm1aIpwAKAyCIi7iuEvRNc7UbyQU6bd6FUmaBlN3OwEQrqcwraRgLHNF9jP/AGV/qEjZNQWh2FTwQQ0f+6z0sQB7rAvK0YPswqMcbiQOFqxQkafFX+UgqvJjls90Lomu95qyU6ZgcyzeMYCTDE4uHO21nVkVTtDgWgUnfezkpk2nDXCm9rXenQoDI5tNXFX0yTWFMUbnOocNshPbE4vzgfBXoOg/TUmtka4ghp7nCzesanNrO0Ogl1lMijLjwcL1PS/oTcPW1H23dd16vpnR9PooA1kQDvPlahg3RbLLfwuHXb08/wAv/SumdF0WhYDBCGgHkiytaPR7g1wFHtaPTQEAAjFUtCOEivC5+nbzhTNPkHlWo4P+W6wnxRDg8o3MrgFRFV8DRnHilJibbv8ACs7MWXWElwPwpWohoYABm0bHem7yqz3Frl3qULJU10xoiUHPc+UY1BZhrcLLOpDP7kk65odVj+U9U8ttupF5NFM/VDgGyvPfrQHdv5TP17dlcHyFZ1U8PQN1IIdRvz8IhrG7nZJXnGa1pJaLz34Tv1JI2h+OcLWsXl6D9U2gd3KAaxpdWf4WOzU1QyaT4pm9w61dZ8xrNnBNWUbNRRGBwshs+11kf5RDVgGtyup5bIk72u9Zu6hysc65rcFyJutZf3i1dTy2RLRNkG1xeBSyf1rRy9G3WNNe5NTGju5UhwByqI1JJokIvWAOSE0xac8F9UgkfQvCSZm4F+5J1Ooaxtbk1DnPJGUD5gAL4HjlZz+oOLfabpJOoe/JvKWjQ9UE+2wPlEHluQcLNbL/ACmCXFufSzq4vt1BLsC031hXIBWO/XsaKDq+fKD9aXGhn5Utakbfr4yRS71m3QPKxhPKTgpn6mUOFkAJp5abi3bdkqvJT8gHCrfqNzucJvrUzhF/Qnmz/CW5o37gKCMkc91G6xnlVnSXvr8lUtVo45v6jmgELQLLPCh0Qcwg4RHndQH6YW1ttBqkcczdRHte1mRRDlsSadr21QOVmT9ODCS00Sk/B57q30b0zqoOxn6aU8yMXzfr/wBIa7pU2/8ATmRg/ubkL6+DNpzTm7gFzp2Ss2lvt/0uFrfpzvGvgDtOQ44o81SUG7mWRt/yvtHVPpPpnUyXsj9CUj7mYBK8B1f6O1/SnPd6bpYuz4+D+V0nbleMeP5N9gaRk5vyrD9ORLtDQMZzwq7mkybWgW3wVvWLCyKJBybUhprhF6Tg/IFVXKL7WFw7KohrKF2hc4u7E+U0xPADnDB8JjIg2wQc8oqttd47LhjH8q2YflKLKefF8oElvvbjhG4Wd1IhGHP5P8IywhpqyPlEVdxGCOFF2SbArOUwg7sjnhcY/wC04tAvaGtY4m7N4UBu6/BTp4NrGkXVYS2scG3WECwCXjsPlAQeL8qxGwuABFA90R07wa29igrAhooi1ya5lGqP7LkV+qNVO/WSBodhXodIYNPdXhVulaXdIHuy08LQ6jII9M5oNYXNt8+624P6iQQQAVlyA+sMe1XOqSB+qdbjbSVnGVoBN3hajL0vRh6r2NGa8L6FpWxw6AXzXdfP/pN7Xy34C91O4nSHbxSzWo+dfXcwMxpwXzqdxIJsL2f1dL6uu9PsvDas7XuaF2k/HK/WdrZLYSSFhyi32tPWA7aBWcRQAPlRV+AtGnyLSHkEmgQmtBbp8FVg8g+7yjK3pBTgFvlh9FopY2jDXSNNL0EjmiNn5Xo/m59MzVkiPvYVNjTV2LV3WH3Kk5xYPtU6/aRS1zqNFUWyua+rrwrWtO5+5UCdzA7/AErlXRqQTD0yC4XflWYJXNdY7rHZW0OuryrImd7AxxxyrKzY9Ro9SHna7ilZkYHMNjCwNBqffnlbTJi9oae69HN1zsZPUNK4P3NaaCRQdFR5XoNRAHxZWVPp/TwpeV1ilhGpJIoA3aGRrdpdRVvUMq7SCwlosAD45XGxuVSDjnBz5SgXNfwVZkaBIaJI+UpworLSxHMA2if8Wuc4tO4PJ+KVcXdjsnhwcz5SUPYfULbUSwe7BQMNC+6Y2T+CtAMMHu/wlkOJseVYLWuz/ahAAPgICwxgsi1zHF0gPKTICHZ4V3RRgt39kHSueNjQDlWGExwg7CPJpKLDJPfZqbqZQINt0URlah+6Rx7/AISoAATZpHVklpz8qxDA55Bc5oHJws2rB6eAueBtNlbej6ZqOoSNgggc6TvtF0r3059Ny9XdvaC2BnMi+o9G6TpOn6b0tPG2Ku/9x/dcuu8duP568f03/ZySwfr5zZzsYL/nwtz/AOXXRhC0HTODhyQ5ewhhaQDRVkguAaG+091w9V6ZxI+YdS/2axmIO6e4xur7HZteH6p0HU6Ccw6iF0b75rBX6LZpWuHFkLH6x0SDXQGR2na54uiQr7qX+ctfGejfTbGyCaayALDV7vpOmaHMLWUB2AS36BsEpbVVilq9MhpuFjrq1144kWmwUPtKfHpg4XRTxEdovhWI2tj3lw9thcddsHDDXAI/KuNjw1Ka4bj4pGJaa0eCtRixYAY193nyhkcSOQqz5qcSeEo6raDaupiy94DOQqj5wCbOFXl1gVIyvnl2A4OUaxbkmaXYyq7nSSmm2rLWtioEWSrDGxiicEqYrMbFq3chqqy6bU77EQP4Xo2xM92FDY2DIyr5T086dNrKBERH7LmaTXk36RA/helc1uBSMRBwsBWcs+mBHpdVY3MAVqPTajd2GFqOgJIpG3TEq4zrP2TNZlw/KNrNRtsOFeVf/TltGt3wmOgJZdUqmsss1H+sFR6UxF7srTEH/m/hSzTVl3Hz/wC6Gsd8epxlqAt1IPDD+623Ri62YCAaUE3VWhrKadY1uA2vhOE84aP6TSR5NLSGkAHClmju8WhqkzUTbbMbW/upbqpj/parj9Ka+1B+mP8ApCM6qu1eoIveM44SnySONWSr7NE/Zbhi00aAfd5UGSXZrsuMhGNt/stX/dgRf7vYMUisgF724Yf4XCGRzgLItbDdFXHCYNKAW0FGmQNAdt+51+E79G9lktdXytVkNACqwn+iNlO5Vw1jCItaawfFKAwH7+Vpv0mdw4CrSQZwi/VUxsceFxjAZVgLtjt6JxDXDciV1UP+64C0wPaTQGEzY3aiWFALi0EUUW0tKgmmn5VZIdE+N9ctKVKwOcMcK7ywXyUD4toPyiM+SCNxyAqs+iaR7QtF7MoXA8g0OR+FFjCk0T4xbTSqymVjS15Dgeb4Xo3+m6xSpajStdmvaeFYtjxnUvpPp3Vbfs/TzEctFNPyV4nq30brunkkRetELoxjd/K+tTaF7SC3hAYSwut3tr3NIvctzty64fBZdO9jySDYxtIylFpawh4Lb8r7T1H6V6X1Vjn/AKcwzH+5i8P1b6L1vTXGSInUwN5c0XtHyuk7cbxjzUTgIwHih2vumOmb9pZlDMXRy+mWAkf6uyiQCt14/wC66awhxAF2EAAcw0LaeaRt05OZBTe6hxbG4hn23hBwAAB22fwmPa0x4FKYN7HiWMhzhw0peomkdMXyANJ5A7IK+xpPIwi9rCHkX2RB8bsAZXQxiXUBrjTUQ1sjACwiw7v4Qu0zWN34LUM0IjY8h2GmqXAesxrA/HKBQYGX8p7y30xuIdjsiMAclSjaPwgW6KIk1x8mlygN3C/K5Ffq7TzDTwUQAAFiazWuknc0cFO1r3BuwOPPF0o0+nYIi+QA15C5tPH9WZv1O3uVk64GBoAWx1iaI655Y7Pwsed/6qUR9/JWoj0v0MN7nEnK9l1DVHS6Uku7H/ovF9Aik6ZI12au68rQ691Uu02R2TNqvHdZ1PrySyYXj3uuRxWt1HWktkaMXawwS53J4XX5GP8AVPVGzSzWtHrnFrTnb7v/AM8FVmsbuqjuB7LI6bGmOKVVmWD4KsatxIIvCTALbST6lbHSzbgfAK0530xotVekwbWb3DFIp92/28DsV6ePjj1+qmrdlVHP2wHdhWZx3dkqnqrbFRAP5WOmuYU50cjflUdREGyCuP8A8ymRkCYVk+E6Ta9paW+89qXNtn7/AHWMHwrDJWtZ7uT8pUkZa/7W3XlRs3ZIBr90F6GRjctIvhbWj1DyAOy8u1zo3d68K9puoFhFuIC1z1jNmvTue9oBUF4mFD7jlUdNrRIASb/KtAlpL2DJ4XeXWMK12l9qx3M2OIXof1DZo9j6Jdwqeq07GuLg1vPcLNhGDMypQqk0bt9t4WtO0OH2i/gKv6R2m1xsblUoyLIK4OO0+AUx7A02RWewQna1uLs+QstHF1bSijkyR4VcPJCNrtt8WrodG700b3b/AHeEkbiLoFEbDc8HwqJD/UcFowu9HTkqlA1hINKzMQQA3iuOAqOhdTi7ylTyj1a218pjaZEbu+3wgZEZXWLdRBypQtsJebBpet+kvpiTrMtSgwwMNySD+4eAo+l/peXrmoaHt9PTsvc+qv4X1zQdMh0Wih08EYjY3FVkLj1078caHp3T4dDpY9NCz04gKAHf5K0I9Nabp9KdpJFlW44DTV57deqSQGngkaPIV6KElgJoH5COKMgjsKOFZbtJ5cCmLpAgFXefhJ1TdsJ3Ns9loOIaKcLVPUu3DCWEeF6xojZf3LrpB08DbR5W31Fm5xFA/lYwhkhlxhp5IXKusaUcm0UpbO6MPv3ZCpNnAfRUP1IbeeVh1jR/VNvnwlnWbXEA/v4WSdY3/UqsmtO5wBNWtRLI25dawts8qr+twcD91ku1JcN24V8pDtV6kojB954rhVi405dV6hABJoq3pWt27iLWS0ObQJ93db3T4S6MEjCC1D7gGhvKuNgdtGR/CnSw0OFf9M7RytSJarRQ+xylsNNH5VwQEcJzIQWZA/hbxztUmRn9RnhWREBJYbdJ7ILN0E4Q7RwrjGqrYaJxx2TBASMHaPCsNjNpnoucbrjKrOqn6e8V+64wbhSvMizR7oPTLX12Q1TELY1PodvOVbdE08hv8rqHjhDVP0soxGRi1bMYrj/CAx54CYaSISXXdqBDtkVho2hQfuCYmlCLBvyuMTaTSLdQU7b4HCYaW2Ju1S5rbaoG7f8ACl42338KYqGtAPt5UlgvceVAw4Ujc9jQQRypgXtAcQG9vuQgEP8Auu+FNkm92DgBF7a+3ae6y1pkbERZjsfyuYKYCDak2VqRNVZYs3dHwFUlLmlakg3AAClTngLjaljcqu0RyqJdI2QYbwpjjEfYBMMm084UaUHQvZYaMNCl0rg7PYrSAa/xlLl08e77c0iKfqncb8JT3Ha147q0/SlwJVcsdHirCrNcHgNsiyjbJQybSHOIP20g37XUDjyjKy6P1cqm6LYrccuMKHAO+4WixnP4J/uQCya7KzqNOXe5huuwwkj7ONpUaA6EEWMpMmj9RpF1StxuoG/KY3Y8HAwgw3QOZk5AwkyxHaS3hwohbr4mURQFrN1GmduO3A+FWLHzn6k+nWahzpYoiH3ZK8ZLoJtPJT2ENX2TVaR5JGTa8x1TpY9N9tBrjC6c9OPXLwU2pkDdiS1hw497VnVaVzHuaLsFVZI5YXhryWgYz3XaOVc+jECeUkObWzaXXm07UbSwBgoJEEbmuLt2KVQ1rWyj0tu2soH7aOa7KIJHN3Osk/KCYF+RQB5+EElgc0+6/hB6KOH0t5a52VxFSU1xP5KI5rX/ANrvtUAEkk8pjo5B9tC/CBjgPa6nFA1k5Y3bXC5V37t5rA8LkH6X6oTHJkblmarqUjdOWgE4pbPXGHZvGAvMSPB07iXVm1zbee1IkOqLnirNhBoAH9QaCLyj1U7XSuJJJCT017Trdw58Kyo92AwaRsgb7m/KyuvyRO0N2L8rah0rpenYwNt3S8L9Sak+odO11Vilrkry09ukkvI7HwqjGkusfC0ZI/0+mIdlyDQ6QSBxO5a6rMZWsYWvsYykhu2PcMFaPUotg/dZEz3CgO6koRNbjQFjui0sJdMGtOO4UjFm/lXenNaZ9wGFvmfqWtyCIafR2MYWa5znyON8C1oaqWoNjTZPlUdj2dhkUV6Pjj9VnmmFxyVka6fdJV4WlPJtaGuxfhY2pdWowuXVbjoiA6ymusguvA4SAMn8p8bt0W0rDQGhjz7mglc2Gi6ggNxSDwtDTGOUEA57oM98JAJrhVtrg6ieMrV1MRBIHHKzywjzkpgtabUGNwF0tvSaw43O4XmiNswVuPVNbwStc9JY9L+nMpDgMjikEp2ja68fKr6HqNDY52SrkoY9t5JPhdt1jFKTTetBvHHhZssT4sAEBa24wGnH2JrtPHrY2lmDws2LHnJfxkC1XcJOHEVx+61dZoXwut7SaOKVL0wRdDd4XKxrVWnXW5cQQfKa9pHDQob9mRZWVExu5u3smtZeAuhYnMAa80tQS1roo7vn4Xbi6QAmxQKi9zib5Rxx2+78A2mhjtp9v2jyvQ/S/wBMv6zM2RzSzTtOTxuU/TP01N1rXgbT6DDl3lfYendKg0OkZDBGGtHbuD5XHrt3441PTunRaPSx6aOJojaPbX/dakWnaDe20en023Ofn5V2OGiFw3XokwMUYAIDU2GI4sYVhjK7JzGV2RNA2OhgIw3aKA4TCNotKfI0D5VAveADaoaiWm8flHqtQB3HCx9Zri0WKsfK59V155I17mvH29+bVItbt4QS6v1HDuT8o437ie65x1zGdqonxkvZfHZZ8mpc5gt3uHfx+VvTtFHvYXkurPdptTY+0KyL6DqdSIyfdhZk/wBRQR2wZc3B/Kyup9WsO2kFYkUT9RKCGkl57crc5cuv6Z8eiPXJtXK2GCPc95rHIXp+n9PfpoN87recn4+Ej6Y+nItCwTzMuciw49gvQPia8gC6HN+UuJP39JjjBlBDaHi16fpzP6YasKGO/ccnhbugkDACRwsujU0gayQ7hgK/6rSIhQzys9hY8brr4VkSNoEHNrUZq1Q31eEYoE1wqwcCbtM3uLQKC251Za0hgN0mMILfdk/CrmUUW3woEgYPu/lVjFtpopt027GVRE+Ox/CkTUclExbLgeOUDic0eUgzWMHKgO8n+EDME1QtFQpBf4XOd4yiGEmlFijnPhCH2FAIJB7hAwC25pp+UqQOaRWPyiJp2CcobO1XQG9zbN5TGSbRX93JSqo2hqnXZymqfuaeXUoH3AnICU4jdVBNjw2uVBAadyGRufdSa02Vz/dyar4UCDYbtFH8Lg5rRRzfyjeCXlw8JJsOz3UxTWP28J7Xjuqzr25wuabb3UVZvuF0m2q4vKDcGxGyeEPqMeBk48opD2tSZGEu+FZLSXdqQvbkKNaWxu2vKe15sXx+Eo4OFLfcB5CGiFfyidBG9uG5QCgK7hGHdiqlVJdGaJIFeFm6jTPjNDhekadzaNUVUnhBJwSqwwWyOvHblWGOsmkUkOyW6UBnu4ItRqVJdTANvPPyqz4SboUPCtOiJBonOEtzXNbXjyo0pOBjNHKgOr7cKy6MvFkKvIA0iu/KgPaHR/KCWPloOCaUkgR4JS3vs2SVdSqs0B7FYPUdHuBFc8r0UlkGjay9XbuQrKzY9Xde0Tun6kvAoH3G1h6yUzut7gQSOAvcfVcJ/TlzBuI5JXiHQ20F2D/C7815uopcAAE1SLAabu0x0NCwDhLEoogD82ujBNl1j2gDIyuMftAuwcnK6o3OO4Uo3RssgfAQLZDRsDP5RhgB93/VNacF9AhLc/cNxafikBPief8AhuJSpQ+MWRlPimc3+ykyWW/ujoeUGaZJXHd5XK4WRONguAXIj9U9Zn9Z9x5b8L5b9QRF/VPcMEf8Ade8drGsa472uB/leF61O2XWufnwsxst0cceia2xZ7LT6RrG6LTF1i+y85qdSQ2MbhyULtY90PpsBduwrIjQ611eTWOc0AnC89Hp/Y97hRJWy7SnSaEulJLiLWQHExPcOLVRWcRwModZqnDT7bwO64twTsyqmod6ncCuyzismRzppyQLytCCo2Cwo2RxtDqFoTKZKazucrrzHOroe2Vza4CiecNaWNPARRhscIZXZZ+qk9xaDkcrt8jmSHOdISRwn7w57ACDlJhJ9OqNn4XOcW2bOPhYait1AgPrgqjsOM5PwrEzy+T3CylkAPs1/JWK0FwIACdpyRQOEt54pMa0ENdnPhIjXicx8VA2q+oi29sHkqIZRDQF5yrjmtmjBGfwtDJkoZI/Cdp59uCKb5XSx5PGMcKpI7loItRV2RomGDdjKzpNK4Psj902J72kZV9rWSx7u6DHkhoZKhrNtUc/hXJ2ClVLcXQx8lQWtHJTHt3ZIWvoNe6OonuwCsKP+k0O8qwZHNLXAijyrOsTHsfS0+sjBBH5WB1HpZinLmfb5HCZodbtLWtf+crakfDNFTqsrr9ZeSjmkgdXYZK0YdQ2YAYyl6vQ2Xu47AHFoING8ODWts8UFzv43Jq2dM95O3IC9J9N/SkvWJWulY5kLDlxxuWl9L/RskjWarqd7APbHXz3X0rS6Vu1scMQawDsKXn67x354I6b0mDRaZkOmiDI2CizuT5W3p9JsbZO6wm6fSBrTildYxrW1S4W67z8hTGAAAC1ZjYTQLcIAAThWmigEkK4NANBqPDQouilPk+aWmQSyHtaoanUho52otVqSw/eV5zW64VysWuvPJmu1ZNt3WsbU6uLSad073D2Akkpep1cccb5HuIrPK8B1/wCoJepzekwOZp2Hgd1JNatxPUOvnW9TMpFsHtFeL5WjouuElscUW9zsAUs7o30pr+ryhzGmCE//AHHNIx/3X0Tov0po+mNbTC+TvIRZKuMzovpei1Oop+ob6Yq9tL0sGmYxgpvCa3T0QW5oeKVtkR20VMa0lrMVSNsfhWGxYRsjd4CuGg9MOakz6IPiNC7VoRkGrRSU1lXwmI8nrunOZbg0g9wqEJxXK9PrdtdsheVkf6eoLWjOSsWOsW2PAwTSssnAbkWAseTUv5xXwkO6gaLSaworbfrcGnD5PlUpuohp5WBNrnbSA42qb5ZpLtxyi42NV1trHENcLPCf05k/UBv9wYvPaTpj9TrWAuJjH3r3uihdDpmxtDWjhVDdLomQsbUYLvlWjBRsgC/7UcbdodkEhNe2wD8LTJMcAI2gVXzymNgaDmj+6awNaM8qI9rrI8qs0sw2MN/g2pbp2taSATfwrLG5A8pvpZrsrIxapfpm9wP4Szpg7ljR+y0fTvspbp75CuGs4aGMuvaz+FQ1+jbGfUYAHNBsgLfdDt4VbUwPkheAB9qSJa8KOozvm9INcWl3JXptDoI3wteXE47LNi6LLsc8tzu8Le6Y13oem4EFvkK3lmdBGha0ENc4ZRt0xH/3CtNkIAyFDoLyFnGtUWwkZ3XSfFITw1G6J1Gmn+EDYXtoAHPwoHhz6vsi9Wm85Q+m4GhakwvrsqmOMgrdWEPqBwtvPCkwPLRd0i/T8V3woFesR2+FxntpCsfpLHPGFzdIAb5RrYpesaPkqRK/uCtAaRnO3K79M3woqsJDsoe1NDxtBv4QyRV2KAc1WLQNJBNIHYUFxGdxH7IS/d3tWMWO31yF28OBHF91HPOFB+043futMpp17nDnAR7ttAfull2xgtoB/KNjrqz/AJQOO0s5VPZtcQT+FaaMkk48JUkbSLylUr1KoF2UWKsmrSniqqv4UFxc0Ndx2WVNI9wrKEnbk4RNNstS5m5vHKioa+hfKL7+MFA9pbQAwiAIb3TF0mWEEEhu3yVjaqAOl3AYH+VsOLg3IPKqakF320FMHlOoQFoko0K/yvmfX4RDrnEmyT/K+v8AUYSY3ccL5d9YadjNU1xNOK6cOX9Pjyc7w5x7UEuFofYQuJ91A+V0G4C6OF6Z8eah1DNhoBVwx1U8kDlWZ5PaHEd0pr2yYKBVvL2gCx/1RvdQAIyjplEjlQIi+jaIhstE+3KESAk+1trnMqe6N/4XOG4+7CKguaDl1HwFylulJaCKr8LkR9eb1cGIsLqcvM9T1r/UsGxa3et9OkbqXGAO+SOF5jXtdGCHAiuSUlaLm1TXyuDjRoLa6IIg0PlNryrHgPJ5+fK2o9WRp2hmCqjX+oOoRtjY1vCxoJozp3R/6sqnrJXPPuBKQXU21cTTpJfTGf2VGaVtHdgog5xZ8tv/ACqEp3uDRYIwmJrppXPIa03WFd0kVO3KrFGBVi3d1b2O2WDtW4xR6ibaatUAwzy+3vymOa+TAyuMfojB5VpEzSBtMby3CRK8UAeXLi8bkqR4oqKVXvvwlkb1J5TPSYBkE/hZUtov2+FeghqBpVeIAONDCsufUYGf2VgGWmuHlWtLbWkdlQEZleHZx5VtsgYWNOSqGzsbIwBvNrMkha2ck8q7NM4OG0qBtmHbcgpU38Jsb/TPisflA6FwmBrgqb9r+EHPb6iS5tGlDCb5KJ7QSMqAJxg/kI5G/wBP9lxZWOyktJasBemnEL7K9NonjU6YUO9rzDNO17iHi74Xo+gdP1Woe2CCJ5ANWr6xZzq+NI/Wva1jfUeD7W+V7T6f+k4unhmp1kYk1By1vZv/AKrT6D9NDQsBw+arc4jj8L12i6V6Tw92Vx/p/TXo4/litotK/UG3N2ALe0+k9NqmFjf9KtN+4j4XB2zIljWhgB5RUOAoa2rPkJu3aSkQDWUU8DHKBv8AhEXhgPhbRxpovgfKzdXqmsJATddqGsbuteY6n1RgZzws2t88u6l1IxupeS6j1bYPef8A+KqdR64ZHuJPJoAJfTuh63rJbLMTHCexH/RYb+Kcs2q6tJ6OmN2a2re6B9Bxwluo6kfUk5DDgD8r03Sui6bp0YjhjO6gNxGVtQac0LytMZv7VfS6FjAAxu1oH29h+FbZBSsiPCOOMhrkUtjO1Wntjx9tV/hNDMj8IwwggEbfAVZpYjwopNLFAYGm7WkJaMpWp20bT5C6uVTmIFknKlWM7WUYiR3XkOpz+jqGi9u4Vu/dep6jIA2w7C8H9Raq5G0bx/3XKu8NdqHEbG42qrIS9xFWfykRzl0LGnk4Ty8MbfgJi6W4Oqjx4SZJCxzr47Ktq+obHGjRyndA0UvUtQNXqAWxtOB5VTXoulQCDT7nBxlk934C9BpX7yAsoYO45/C2+ntbtBSNLsMZ22OOyuemRELFqYaMWOysggx5WowrNYALIrCVBGWg+CVZLd1lvIwuiZ6Zp2b7rSWmMjpto2hNiPbsEyuw48qudpPpbMqU2nVyhc8AUeDwqzpRCj0fUa78JttBpxyi9bb7f2ViWrHS+lsl0Tg5gcfKqa2CPT60ta3b7QtXpvVINPEYnkDabKy+odSi1mtLoyKC3fjlz9QKLMFRtUseKXPdbwFzdUtwQPKks2vUBwHKkvoX28KCWMyiLG9+UtjsoyLyg4DsPtU7Aw47qWAAGzko8BgFWggAHngcqdzbpvCAgOwDSlpAIBwB3CijzWDRUGgNrwfyEYoj7b+ShdlBVLtwSTyVacyn00cKvNu3cLFbhZLeCpZGXCwRtRCi0D+7kqWkt9x4KQqf07XCgD82lOhde1ppNBIzdLrD8DnyqzirJC8NyMXygDvf+ArUoOwiykhmFplEcnvRh25JLKUn2cZUqmOZaU8WK8JrH2MoxH6hLiRR7KNKTDbqVgv2gBQ+AA+0UkneDZ4KIsepY4tDdu5pIa8tdZ4XGUPdfhAx4s1u5VHVs9NWy9V5XD/UCgxta7+kV80+tI2idrq3X/hfUdSzcHd187+toY9gJPuWuWOvj5+11TGm7h5QSTlhI27e9qwQYWb4Pce4VTUTuf73t93il6Z8eYh+oLifUbjsEUbo9p9tJbQJiaBscqHR0KQPEcT4nku20OPKGSL+kNjsBILSAoMriKyiGRvcPlSbv/hpbX7MeFMs9vFFBZbqJGMa0NoALkr9SR2tcg+76/p9NLy4ba4Xzz6g2Mmc1htel6h1jViNzXi6aTwvEdU1JllceM8eUkWq2m04kduIH/qnubJBIAb2jCDQztEm12G4V7WywSMNd/lVFKaa21ZN/CqueaFu45wlve1gfs7JLtUCDd5W2RunIGHcqsTukybJ7IXB8v8Aw8flOhhDDb8lUWoGbWhxACbuBZZyDilXfq2i4x2VV2pdGSA4UfhXWcXA+OIPINH4WdNq3SPLGpcj3POCuhBDySpqnNPt3O7JJkabtHJIBG6+/wD6qm5wB20d3dZU3dfGfypa55LqcT/5Utovsf2VnTxe+m4vlAyGJwAJvPlPdGHAYVqGESj0wPeOCmM0MrpAAODtcD5WgnT6NwiJDe94VeSOV0oLWVnjuvTDTGCRmljjc9xAc5w8rYj+kNRqmtljjLTy75UHhotLLPqmxsYbJAOOynW6d2k1QDGVXcL6dpPpR+nG/wBOpe5KodY+knNaxzGOJJJd3tNXHz+O5gdzKPlV5dG7O01a9ufpuV0BAgkY4DkhZ0X0/qHSEvBbG3k0mmPJN05DRaL0SHm2XnwvQf7mkc8tawuZ2eOyjVaaPpehPubLO/OMgfAQxgbQH7SKKdHA4kuY0OAGWlObD6jd8YcK+4kXS3fp36fm61ro2MBEYI3Uatc+riznVb6e+ltR1nUAxtLIQbdIey+wdD+mdL07ThkcTSay48u/KtaDpMGg0jIIYtjW/wA2t3TQA7aaBjNd15uutr1885D9FoGCJvsFDhXxACK2ilOnaGtI+FaY2xlYxu3Fb0dvBpQGOJ8FWnxoXAUrGd0raRQtNNXk5S91H8IvUBHZVBE7Qbwqmo1IYzNH8pmok9p2lY+sE0mGUjUVNfqnS2xrgF5TrWm1mr9PT6FjnPe7a53i16xmgbv3yEkjteFcZAwZa3b+FlrXkelfRen0skcmtAlkGdtYBXqYdJtaGtoDwFZawueMccKxDFZzarIIID3Fqw2ENoAUnRN2muyYWgO/CuJpAaASCO6ZtHih3Uvb7rAUtvPwtQGxtfdjwpw08Cl26rvykueSCCiHvII7BV5Las87Q72r21b+qO4sG22+F5+jTqS29rW4H8r134X6nTpaR1Gp4/ZbrX35d2O3l9N+l/pt35m11E4a5tZ+VqR6a23n0z+yq6zR6i6vV243W5pNE5jGknz8rO+P8A+e+r9F+m29P1b9w8r0un0oY4H7flWNIwtaW+V1e9h4/wAK38+ef9v0n2b2D2hZ2r07mMeG8grP6fqa6X9Q6p03Ua36wZ6Y743Wr06rT1GubY8K38f8A5n7/AM+s9J+ntZ/q486/p9W5p+g+6u67p2p/1n6j0+rOms7rW07T63qE44Wt0+6e7T7uF358b35/366V06bTX9K1Z6/q9N5+m4Y+Vq6zp/q6oZ48rK67qJ3aj0Y35+V216r3x7g7C3P2/5b5+r03/AFD9O0+j0rNO520E4Xhuo9K0bepk6jQ4r6d1m7076T4/Zed+n7X26c14/lcz1/t/P3z9H6N9I9L/AMa+r5u67d+27vZed1f4T/r7X39N7P3z6F9F/wBx/wB3+p+1+P8A+z+pf8P6d7f9f/uf8f8APfT9I/o/1+r/ANX/ANX/APn+n/6v/wB3/wDb/wDbf9f/ANb/AK3/AG//AF3/AFv/AFX/AFH/AFf/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/AFH/