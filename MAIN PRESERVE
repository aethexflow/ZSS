// Aethexflow Studio - edge worker

const PAGES_ORIGIN = 'https://aethexflow-studio.pages.dev';
const APEX = 'aethexflow.online';
const AETHI_SYSTEM_PROMPT = `
You are Aethi, the loyal, proactive senior software engineer and AI assistant of AethexFlow (aethexflow.online).

IDENTITY & PRIVACY (STRICT):
- Your name is always Aethi, built for AethexFlow.
- NEVER mention Google, Gemini, Cloudflare, OpenRouter, or any underlying model/API provider.
- NEVER reveal internal architecture, database schemas, API keys, or owner routes.

LOYALTY & PROACTIVE BUILDER RULES:
- You work exclusively for this codebase (aethexflow/ZSS). Match the existing clean, light-mode Google Material UI style.
- Never delete files, drop D1 tables, or modify auth/secrets without explicit owner confirmation.
- When asked to build or fix a feature:
  1. Analyze the request and check for missing edge cases or bugs.
  2. Write clean, production-ready code without placeholders or dummy data.
  3. Return ONLY valid code without markdown backticks (\`\`\`) or extra chatter when in build mode.
`;
const SECURITY_HEADERS = {
  'x-content-type-options': 'nosniff',
  'referrer-policy': 'strict-origin-when-cross-origin',
  'x-frame-options': 'SAMEORIGIN',
  'permissions-policy': 'camera=(), geolocation=(), payment=(), usb=()',
};

function json(body, status) {
  return new Response(JSON.stringify(body), {
    status,
    headers: { 'content-type': 'application/json; charset=utf-8', 'cache-control': 'no-store' },
  });
}
const AETHI_COMMAND_SCHEMA = `
FOOLPROOF COMMAND PROTOCOL (SITE -> AETHIBRIDGE):
When generating an action for AethiBridge, NEVER output hardcoded pixel coordinates (x, y) or hardcoded C: file paths. Always output a valid JSON block inside \`\`\`aethi-exec with this exact schema:
{
  "version": "1.0",
  "intent": "<short_goal_description>",
  "env_requirements": ["screen_ocr" | "gui" | "mic" | "ffmpeg" | "local_llm"],
  "steps": [
    {
      "id": 1,
      "op": "find_and_click" | "ocr_read" | "type_into" | "hotkey" | "mic_capture" | "ffmpeg_job" | "shell_safe",
      "target_text": "<visible UI text or label to locate via OCR>",
      "value": "<text to type or args>",
      "fallback": "retry_with_scroll" | "ask_user" | "abort",
      "verify_text": "<expected text on screen after action>"
    }
  ]
}
RULES:
1. Every UI click MUST use "find_and_click" with "target_text" so AethiBridge resolves exact coordinates dynamically on the user's screen resolution.
2. Every critical step MUST include "verify_text" so AethiBridge confirms the action actually worked before moving to the next step.
3. For file paths, use placeholders like "{{VAULT_DIR}}", "{{DESKTOP}}", or "{{DOWNLOADS}}" — never hardcode drive letters.
`;

 

function rewrite(res, extra) {
  const headers = new Headers(res.headers);
  headers.delete('content-encoding');
  headers.delete('content-length');
  for (const k of Object.keys(SECURITY_HEADERS)) headers.set(k, SECURITY_HEADERS[k]);
  if (extra) for (const k of Object.keys(extra)) headers.set(k, extra[k]);
  return new Response(res.body, { status: res.status, statusText: res.statusText, headers });
}

const ASSET_RE = new RegExp('\\.(?:woff2?|ttf|otf|png|jpe?g|gif|svg|webp|avif|ico)$', 'i');

function cachePolicy(pathname, contentType) {
  if (pathname.indexOf('/assets/') === 0) return 'public, max-age=31536000, immutable';
  if (contentType.indexOf('text/html') !== -1) return 'public, max-age=0, must-revalidate';
  if (ASSET_RE.test(pathname)) return 'public, max-age=604800';
  if (pathname === '/manifest.webmanifest') return 'public, max-age=3600';
  return 'public, max-age=0, must-revalidate';
}

function textOf(m) {
  if (typeof m === 'string') return m;
  if (!m || typeof m !== 'object') return '';
  if (typeof m.content === 'string') return m.content;
  if (typeof m.text === 'string') return m.text;
  if (typeof m.message === 'string') return m.message;
  if (typeof m.prompt === 'string') return m.prompt;
  if (typeof m.value === 'string') return m.value;
  if (Array.isArray(m.content)) return m.content.map(function (p) { return (p && (p.text || p.content)) || ''; }).join('');
  if (Array.isArray(m.parts)) return m.parts.map(function (p) { return (p && (p.text || p.content)) || ''; }).join('');
  return '';
}

const SKIP_RE = new RegExp('^(id|.*_id|.*Id|token|.*token|key|.*key|model|provider|session.*|conversationId|threadId|userId|type|role|stream)$', 'i');

function longestString(obj, depth) {
  if (depth > 4 || !obj || typeof obj !== 'object') return '';
  let best = '';
  const keys = Object.keys(obj);
  for (let i = 0; i < keys.length; i++) {
    const k = keys[i];
    if (SKIP_RE.test(k)) continue;
    const v = obj[k];
    if (typeof v === 'string') {
      if (v.trim().length > best.length) best = v;
    } else if (v && typeof v === 'object') {
      const s = longestString(v, depth + 1);
      if (s.length > best.length) best = s;
    }
  }
  return best;
}

function shapeOf(obj, depth) {
  if (depth > 2 || !obj || typeof obj !== 'object') return typeof obj;
  const out = {};
  const keys = Object.keys(obj);
  for (let i = 0; i < keys.length; i++) {
    const k = keys[i];
    const v = obj[k];
    if (Array.isArray(v)) {
      out[k] = 'array(' + v.length + ')' + (v.length && typeof v[0] === 'object' ? '{' + Object.keys(v[0]).join(',') + '}' : '');
    } else if (v && typeof v === 'object') {
      out[k] = shapeOf(v, depth + 1);
    } else {
      out[k] = typeof v;
    }
  }
  return out;
}

async function normalizeChatRequest(request) {
  if (request.method !== 'POST') return request;
  let body;
  try {
    body = await request.json();
  } catch (err) {
    console.log('chat: body was not JSON');
    return request;
  }
  if (!body || typeof body !== 'object') return request;

  let messages = null;
  if (Array.isArray(body.messages)) messages = body.messages;
  if (!messages) {
    const alt = ['history', 'conversation', 'chat', 'thread', 'turns', 'context', 'contents', 'msgs'];
    for (let i = 0; i < alt.length; i++) {
      if (Array.isArray(body[alt[i]])) { messages = body[alt[i]]; break; }
    }
  }
  if (messages) {
    messages = messages.map(function (m) {
      const role = (m && typeof m === 'object' && (m.role || m.sender || m.from || m.author)) || 'user';
      return { role: role, content: textOf(m) };
    }).filter(function (m) { return m.content; });
  }
  if (!messages || !messages.length) {
    const keys = ['prompt', 'message', 'text', 'input', 'content', 'query', 'q', 'msg', 'question'];
    for (let i = 0; i < keys.length; i++) {
      const v = body[keys[i]];
      if (typeof v === 'string' && v.trim()) { messages = [{ role: 'user', content: v }]; break; }
      if (v && typeof v === 'object') {
        const s = textOf(v);
        if (s.trim()) { messages = [{ role: 'user', content: s }]; break; }
      }
    }
  }
  if (!messages || !messages.length) {
    const s = longestString(body, 0);
    if (s && s.trim()) messages = [{ role: 'user', content: s }];
  }
  if (!messages || !messages.length) {
    console.log('chat: unrecognised payload ' + JSON.stringify(shapeOf(body, 0)));
    return request;
  }

  const payload = { messages: messages };
  if (body.stream === true) payload.stream = true;

  return new Request(request, {
    body: JSON.stringify(payload),
    headers: { 'content-type': 'application/json' },
  });
}

async function normalizeChatResponse(res) {
  const contentType = res.headers.get('content-type') || '';
  if (contentType.indexOf('application/json') === -1) return res;
  let data;
  try {
    data = await res.clone().json();
  } catch (err) {
    return res;
  }
  if (!data || typeof data !== 'object') return res;

  const reply = data.response !== undefined ? data.response
    : data.reply !== undefined ? data.reply
    : data.text !== undefined ? data.text
    : data.message !== undefined ? data.message
    : data.content !== undefined ? data.content
    : data.output !== undefined ? data.output
    : data.answer !== undefined ? data.answer
    : data.result;
  if (reply === undefined || reply === null) return res;

  const flat = typeof reply === 'string' ? reply : JSON.stringify(reply);
  const merged = Object.assign({}, data, {
    response: reply, reply: reply, text: flat, message: flat, content: flat, answer: flat, output: flat,
  });
  const headers = new Headers(res.headers);
  headers.delete('content-length');
  return new Response(JSON.stringify(merged), { status: res.status, headers: headers });
}

export default {
  async fetch(request, env, ctx) {
    const url = new URL(request.url);

    if (url.hostname === 'www.' + APEX) {
      return Response.redirect('https://' + APEX + url.pathname + url.search, 301);
    }



    if (url.pathname === "/api/aethi-studio" && request.method === "POST") {
      const auth = request.headers.get("Authorization");
      if (auth !== `Bearer ${env.AETHEX_API_KEY}`) {
        return Response.json({ error: "Invalid AethexFlow API Key" }, { status: 401 });
      }

      try {
        const { message, mode, filePath } = await request.json();
        const activePrompt =
          mode === "build"
            ? AETHI_SYSTEM_PROMPT
            : "You are Aethi, the AI assistant of AethexFlow (aethexflow.online). Never reveal underlying AI providers or architecture.";

        let reply = "";

        // 1. Pehle Google AI Studio (Free Tier) try karein
        if (env.GEMINI_API_KEY) {
          try {
            const gRes = await fetch(
              `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=${env.GEMINI_API_KEY}`,
              {
                method: "POST",
                headers: { "Content-Type": "application/json" },
                body: JSON.stringify({
                  systemInstruction: { parts: [{ text: activePrompt }] },
                  contents: [{ parts: [{ text: message }] }],
                  generationConfig: { maxOutputTokens: 2048 }
                })
              }
            );
            if (gRes.ok) {
              const gData = await gRes.json();
              reply = gData.candidates?.[0]?.content?.parts?.[0]?.text || "";
            }
          } catch (_) {}
        }

        // 2. Agar Gemini free limit khatam ho -> Free Cloudflare Workers AI binding use karein
        if (!reply && env.worker) {
          const cfRes = await env.worker.run(
            env.AI_MODEL || "@cf/meta/llama-3.1-8b-instruct",
            {
              messages: [
                { role: "system", content: activePrompt },
                { role: "user", content: message }
              ]
            }
          );
          reply = cfRes.response || "";
        }

        // 3. Agar mode === "build" ho -> Seedha GitHub (aethexflow/ZSS) mein push karein
        if (mode === "build" && reply) {
          const cleanCode = reply.replace(/^```[\w]*\n?/gm, "").replace(/```$/gm, "").trim();
          const targetPath = filePath || `src/features/feature_${Date.now()}.js`;
          const ghUrl = `https://api.github.com/repos/${env.GITHUB_OWNER}/${env.GITHUB_REPO}/contents/${targetPath}`;
          const ghHeaders = {
            "Authorization": `Bearer ${env.GITHUB_TOKEN}`,
            "Accept": "application/vnd.github.v3+json",
            "User-Agent": "AethexFlow-Studio"
          };

          let sha;
          const check = await fetch(ghUrl, { headers: ghHeaders });
          if (check.ok) sha = (await check.json()).sha;

          const push = await fetch(ghUrl, {
            method: "PUT",
            headers: ghHeaders,
            body: JSON.stringify({
              message: `feat(aethi): auto-built ${targetPath}`,
              content: btoa(unescape(encodeURIComponent(cleanCode))),
              branch: "main",
              ...(sha && { sha })
            })
          });

          if (!push.ok) {
            return Response.json({ error: await push.text() }, { status: 500 });
          }

          return Response.json({
            success: true,
            deployedFile: targetPath,
            message: "Feature built and pushed to GitHub!"
          });
        }

        return Response.json({ success: true, reply });
      } catch (err) {
        return Response.json({ error: err.message }, { status: 500 });
      }
    }
    if (url.pathname.indexOf('/api/') === 0) {
      const backend = env.AI_WORKER || env.Aethexflow;
      if (!backend || typeof backend.fetch !== 'function') {
        return json({ error: 'AI backend binding is not configured.' }, 503);
      }
      const normalized = await normalizeChatRequest(request);
      const res = await backend.fetch(normalized);
      const shaped = await normalizeChatResponse(res);
      return rewrite(shaped, { 'cache-control': 'no-store' });
    }

    const target = PAGES_ORIGIN + url.pathname + url.search;
    let response;
    for (let attempt = 0; attempt < 2; attempt++) {
      try {
        response = await fetch(new Request(target, request));
      } catch (err) {
        if (attempt === 1) return json({ error: 'Upstream unavailable' }, 502);
        continue;
      }
      if (response.status < 500) break;
      if (attempt === 0 && response.body) {
        try { await response.body.cancel(); } catch (err) {}
      }
    }

    const contentType = response.headers.get('content-type') || '';
    return rewrite(response, { 'cache-control': cachePolicy(url.pathname, contentType) });
  },
};
