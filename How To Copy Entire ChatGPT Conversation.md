# 1. Raw TXT

```
(async()=>{
  const scrollable = document.querySelector('[data-scroll-root]') || document.scrollingElement;
  console.log('Mulai. Container:', scrollable);
  let prevTop = -1, stableCount = 0;
  while (stableCount < 3) {
    scrollable.scrollBy(0, -1000); // langkah lebih besar
    await new Promise(r => setTimeout(r, 150)); // delay lebih pendek
    const unrendered = document.querySelectorAll('[data-is-intersecting="false"]').length;
    console.log('Belum ter-render:', unrendered, '| scrollTop:', scrollable.scrollTop);
    if (scrollable.scrollTop === prevTop) stableCount++; else stableCount = 0;
    prevTop = scrollable.scrollTop;
    // Kalau sudah tidak ada yang "false" lagi, langsung berhenti (tidak perlu nunggu stable count)
    if (unrendered === 0) break;
  }
  console.log('Scroll selesai. Mengambil data...');
  const containers = [...document.querySelectorAll('[data-turn-id-container]')];
  let collected = [];
  containers.forEach(c => {
    const msgEl = c.querySelector('[data-message-author-role]');
    if (msgEl) {
      collected.push({ role: msgEl.getAttribute('data-message-author-role'), text: msgEl.innerText.trim() });
    }
  });
  const output = collected.map(m => `\n\n=== ${m.role === 'user' ? 'USER' : 'ASSISTANT'} ===\n${m.text}`).join('');
  const a = document.createElement('a');
  a.href = URL.createObjectURL(new Blob([output]));
  a.download = 'chat_full.txt';
  a.click();
  console.log('SELESAI. Total pesan:', collected.length, '/', containers.length);
})();


apakah format md nya bisa sesuai? atau tak ada yang berubah
```

# 2. Markwdown

```
(async()=>{
  const scrollable = document.querySelector('[data-scroll-root]') || document.scrollingElement;
  console.log('Mulai. Container:', scrollable);
  let prevTop = -1, stableCount = 0;
  while (stableCount < 3) {
    scrollable.scrollBy(0, -1000);
    await new Promise(r => setTimeout(r, 150));
    const unrendered = document.querySelectorAll('[data-is-intersecting="false"]').length;
    console.log('Belum ter-render:', unrendered, '| scrollTop:', scrollable.scrollTop);
    if (scrollable.scrollTop === prevTop) stableCount++; else stableCount = 0;
    prevTop = scrollable.scrollTop;
    if (unrendered === 0) break;
  }
  console.log('Scroll selesai. Mengambil data...');

  // Fungsi convert elemen HTML jadi Markdown
  function htmlToMarkdown(el) {
    let md = '';
    el.querySelectorAll('h1,h2,h3,h4,p,ul,ol,pre,li,strong,code,hr').forEach(node => {
      if (node.closest('ul, ol') && node.tagName !== 'LI') return; // hindari duplikat isi list
    });

    function walk(node) {
      let out = '';
      node.childNodes.forEach(child => {
        if (child.nodeType === 3) { out += child.textContent; return; } // text node
        const tag = child.tagName;
        switch (tag) {
          case 'H1': out += `\n# ${walk(child)}\n`; break;
          case 'H2': out += `\n## ${walk(child)}\n`; break;
          case 'H3': out += `\n### ${walk(child)}\n`; break;
          case 'STRONG': out += `**${walk(child)}**`; break;
          case 'EM': out += `*${walk(child)}*`; break;
          case 'CODE': out += `\`${walk(child)}\``; break;
          case 'PRE': out += `\n\`\`\`\n${child.innerText}\n\`\`\`\n`; break;
          case 'UL': child.querySelectorAll(':scope > li').forEach(li => out += `- ${walk(li)}\n`); break;
          case 'OL': {
            let i = 1;
            child.querySelectorAll(':scope > li').forEach(li => { out += `${i}. ${walk(li)}\n`; i++; });
            break;
          }
          case 'LI': break; // sudah ditangani di UL/OL
          case 'P': out += `\n${walk(child)}\n`; break;
          case 'HR': out += `\n---\n`; break;
          case 'BR': out += `\n`; break;
          default: out += walk(child);
        }
      });
      return out;
    }
    return walk(el).replace(/\n{3,}/g, '\n\n').trim();
  }

  const containers = [...document.querySelectorAll('[data-turn-id-container]')];
  let collected = [];
  containers.forEach(c => {
    const msgEl = c.querySelector('[data-message-author-role]');
    if (msgEl) {
      const role = msgEl.getAttribute('data-message-author-role');
      const markdownDiv = msgEl.querySelector('.markdown') || msgEl; // ambil div markdown kalau ada (assistant), atau langsung (user)
      const md = htmlToMarkdown(markdownDiv);
      collected.push({ role, text: md });
    }
  });

  const output = collected.map(m => `\n\n## ${m.role === 'user' ? '🧑 USER' : '🤖 ASSISTANT'}\n\n${m.text}`).join('\n\n---');
  const a = document.createElement('a');
  a.href = URL.createObjectURL(new Blob([output], { type: 'text/markdown' }));
  a.download = 'chat_full.md';
  a.click();

  console.log('SELESAI. Total pesan:', collected.length, '/', containers.length);
})();
```
