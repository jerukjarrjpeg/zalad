// Vercel serverless function: /api/projects
// GET  -> public: returns the project list (and whether YOUR key may edit)
// POST -> needs a valid X-Admin-Key header: add / update / delete
//
// Setup (Vercel dashboard):
//   1. Storage -> add an Upstash Redis database and connect it to this project
//      (this creates KV_REST_API_URL and KV_REST_API_TOKEN automatically).
//   2. Settings -> Environment Variables -> ADMIN_KEYS = key1,key2,key3
//      (one long random key per person you allow; comma separated). Then redeploy.
const crypto = require('crypto');

const REDIS_URL = process.env.KV_REST_API_URL || process.env.UPSTASH_REDIS_REST_URL;
const REDIS_TOKEN = process.env.KV_REST_API_TOKEN || process.env.UPSTASH_REDIS_REST_TOKEN;
const STORE_KEY = 'zalad:projects';
const MAX_ITEMS = 300;

const SEED = [
  { id: 'seed-1', title: 'Project One',   meta: 'Design · 2025', cat: 'Design', img: '', link: '', desc: 'Short description of the project. Lead with the outcome.' },
  { id: 'seed-2', title: 'Project Two',   meta: 'Code · 2025',   cat: 'Code',   img: '', link: '', desc: 'Short description of the project. Lead with the outcome.' },
  { id: 'seed-3', title: 'Project Three', meta: 'Code · 2024',   cat: 'Code',   img: '', link: '', desc: 'Short description of the project. Lead with the outcome.' }
];

const storageReady = () => Boolean(REDIS_URL && REDIS_TOKEN);

async function redis(cmd) {
  const r = await fetch(REDIS_URL, {
    method: 'POST',
    headers: { Authorization: 'Bearer ' + REDIS_TOKEN, 'Content-Type': 'application/json' },
    body: JSON.stringify(cmd)
  });
  const j = await r.json().catch(() => ({}));
  if (!r.ok || j.error) throw new Error(j.error || 'Storage error');
  return j.result;
}

async function readItems() {
  if (!storageReady()) return SEED.map(p => ({ ...p }));
  const raw = await redis(['GET', STORE_KEY]);
  if (!raw) return SEED.map(p => ({ ...p }));
  try { const a = JSON.parse(raw); return Array.isArray(a) ? a : []; } catch (e) { return []; }
}
const writeItems = items => redis(['SET', STORE_KEY, JSON.stringify(items)]);

// Compare against every allowed key without stopping early (no timing leaks).
function isAdmin(req) {
  const given = String(req.headers['x-admin-key'] || '');
  const keys = String(process.env.ADMIN_KEYS || '').split(',').map(s => s.trim()).filter(Boolean);
  if (!given || !keys.length) return false;
  const h = s => crypto.createHash('sha256').update(s).digest();
  const g = h(given);
  let ok = false;
  for (const k of keys) { if (crypto.timingSafeEqual(g, h(k))) ok = true; }
  return ok;
}

function clean(item) {
  const s = (v, n) => String(v == null ? '' : v).trim().slice(0, n);
  const out = {
    title: s(item && item.title, 80),
    cat: s(item && item.cat, 30) || 'Other',
    meta: s(item && item.meta, 60),
    link: s(item && item.link, 500),
    img: s(item && item.img, 500),
    desc: s(item && item.desc, 400)
  };
  if (!out.title) return { error: 'A title is required.' };
  if (out.link && !/^https?:\/\//i.test(out.link)) return { error: 'The link must start with http:// or https://' };
  if (out.img && !/^(https?:\/\/|[\w./-]+$)/i.test(out.img)) return { error: 'The image must be an http(s) URL or a plain file path.' };
  return { item: out };
}

module.exports = async function handler(req, res) {
  res.setHeader('Cache-Control', 'no-store');
  try {
    const admin = isAdmin(req);

    if (req.method === 'GET') {
      return res.status(200).json({ items: await readItems(), canEdit: admin, storage: storageReady() });
    }

    if (req.method !== 'POST') {
      res.setHeader('Allow', 'GET, POST');
      return res.status(405).json({ error: 'Method not allowed.' });
    }

    if (!admin) {
      await new Promise(r => setTimeout(r, 400)); // slow down guessing
      return res.status(401).json({ error: 'That key is not allowed to edit.' });
    }
    if (!storageReady()) {
      return res.status(503).json({ error: 'Storage is not connected yet. Add the Upstash Redis database in Vercel.' });
    }

    const body = typeof req.body === 'string' ? JSON.parse(req.body || '{}') : (req.body || {});
    let items = await readItems();

    if (body.action === 'add') {
      if (items.length >= MAX_ITEMS) return res.status(400).json({ error: 'The library is full.' });
      const c = clean(body.item); if (c.error) return res.status(400).json({ error: c.error });
      items.unshift({ id: crypto.randomUUID(), ...c.item });
    } else if (body.action === 'update') {
      const i = items.findIndex(p => p.id === body.id);
      if (i < 0) return res.status(404).json({ error: 'That project no longer exists.' });
      const c = clean(body.item); if (c.error) return res.status(400).json({ error: c.error });
      items[i] = { id: items[i].id, ...c.item };
    } else if (body.action === 'delete') {
      items = items.filter(p => p.id !== body.id);
    } else if (body.action === 'check') {
      return res.status(200).json({ items, canEdit: true, storage: true });
    } else {
      return res.status(400).json({ error: 'Unknown action.' });
    }

    await writeItems(items);
    return res.status(200).json({ items, canEdit: true, storage: true });
  } catch (e) {
    return res.status(500).json({ error: 'Something went wrong on the server.' });
  }
};
