# Read-only scan script

Loaded from [SKILL.md](../SKILL.md) for the `use_figma` scan in step 2.

Adapt as needed. Switch to the right page first, scan only the scoped node, and return aggregated results so large files don't flood context. Run a second, targeted script when you need detail, such as spacing values by layer name.
 
```js
const page = await figma.getNodeByIdAsync(PAGE_ID);
await figma.setCurrentPageAsync(page);
const root = await figma.getNodeByIdAsync(SECTION_ID);
const SKIP = /^(Annotation Header|Sticky Note|Dev annotation)$/;
const DEFAULT_NAME = /^(Frame|Group|Rectangle|Ellipse|Vector|Line)\s*\d+$/i;
const GENERIC_NAME = /^(Image frame|Container|Content|Wrapper)$/i;
const hex = c => '#' + [c.r,c.g,c.b].map(v => Math.round(v*255).toString(16).padStart(2,'0')).join('');
const out = { screens: [], defaultNames: [], genericNames: 0, hardcodedFills: {}, boundColl: {}, spacing: {}, text: {}, detached: [], localComponents: {}, scanned: 0 };
const vc = {}, cc = {};
async function coll(id) {
  if (vc[id]) return vc[id];
  const v = await figma.variables.getVariableByIdAsync(id);
  if (!v) return (vc[id] = { token: '?', collection: '?' });
  if (!cc[v.variableCollectionId]) { const c = await figma.variables.getVariableCollectionByIdAsync(v.variableCollectionId); cc[v.variableCollectionId] = c ? c.name : '?'; }
  return (vc[id] = { token: v.name, collection: cc[v.variableCollectionId] });
}
const screenOf = n => { let p = n; while (p.parent && p.parent.id !== root.id) p = p.parent; return p.name; };
async function walk(n) {
  if (SKIP.test(n.name) || (n.type === 'VECTOR' && n.name.includes('-->'))) return;
  if (n.type === 'INSTANCE') {               // count it, never descend or read its own props
    const mc = await n.getMainComponentAsync();
    if (mc && !mc.remote) { const k = mc.parent && mc.parent.type === 'COMPONENT_SET' ? mc.parent.name : mc.name; (out.localComponents[k] ||= { count: 0, sample: n.id }).count++; }
    return;
  }
  out.scanned++;
  const t = n.type;
  if (n.parent && n.parent.id === root.id && t === 'FRAME') out.screens.push({ id: n.id, name: n.name });
  if (['FRAME','GROUP','COMPONENT'].includes(t)) {
    if (DEFAULT_NAME.test(n.name.trim()) && 'children' in n && n.children.length) out.defaultNames.push({ id: n.id, name: n.name, screen: screenOf(n), children: n.children.slice(0, 4).map(c => c.name) });
    else if (GENERIC_NAME.test(n.name.trim())) out.genericNames++;
  }
  if ('fills' in n && Array.isArray(n.fills)) {
    const bound = (n.boundVariables && n.boundVariables.fills) || [];
    n.fills.forEach((f, i) => {
      if (f.visible === false || f.type !== 'SOLID' || bound[i] || n.fillStyleId) return;
      const k = hex(f.color); (out.hardcodedFills[k] ||= { count: 0, samples: [] }).count++;
      if (out.hardcodedFills[k].samples.length < 4) out.hardcodedFills[k].samples.push({ id: n.id, name: n.name, screen: screenOf(n) });
    });
    for (const b of bound) if (b) { const info = await coll(b.id); const k = info.collection + ' :: ' + info.token; (out.boundColl[k] ||= 0); out.boundColl[k]++; }
  }
  if (n.layoutMode && n.layoutMode !== 'NONE') {
    const bv = n.boundVariables || {};
    for (const p of ['paddingLeft','paddingRight','paddingTop','paddingBottom','itemSpacing']) if (n[p] > 0 && !bv[p]) {
      const k = (p === 'itemSpacing' ? 'gap ' : 'padding ') + n[p];
      (out.spacing[k] ||= { count: 0, layers: [] }).count++;
      if (out.spacing[k].layers.length < 4 && !out.spacing[k].layers.includes(n.name)) out.spacing[k].layers.push(n.name);
    }
  }
  if (t === 'TEXT') {
    const sid = n.textStyleId; let issue = null;
    if (sid === figma.mixed) issue = 'mixed styles';
    else if (!sid) issue = 'no text style';
    else { const s = await figma.getStyleByIdAsync(sid); if (s && !s.remote) issue = 'local style: ' + s.name; }
    if (issue) { (out.text[issue] ||= { count: 0, samples: [] }).count++; if (out.text[issue].samples.length < 3) out.text[issue].samples.push({ id: n.id, chars: n.characters.slice(0, 40), screen: screenOf(n) }); }
  }
  if (t === 'FRAME' && n.detachedInfo) out.detached.push({ id: n.id, name: n.name, screen: screenOf(n) });
  if ('children' in n) for (const c of n.children) await walk(c);
}
await walk(root);
return out;
```
 
Text placed directly in the section, not inside a screen, is usually an annotation label. Check the `screen` value in the samples before reporting it.
