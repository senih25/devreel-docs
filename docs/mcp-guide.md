# User-Approved (Fail-Closed) MCP Guide / Kullanıcı Onaylı MCP Rehberi

## How Fail-Closed MCP Works

DevReel enforces a **fail-closed** human-in-the-loop gate for all AI agent capture requests:

1. **Default Off (`armed: false`):** Connecting an MCP client does not grant silent background recording access.
2. **Explicit Side Panel Consent:** When an AI coding agent (ChatGPT, Claude, Codex, Cursor, etc.) requests a screenshot or short tab clip, DevReel opens an approval prompt in the browser side panel showing the target tab and action.
3. **Deny or Close = Abort:** If you click **Deny**, close the prompt, or let it time out, the MCP bridge returns an explicit refusal/timeout and **no media is captured**.
4. **Token Usage:**
   - **Free:** 25 MCP tokens included (no credit card required).
   - **Pro:** $9.99/month (+ applicable tax) for 500 MCP tokens/month (up to 1,000-token cap).
   - **Manual local captures:** Always unlimited (`0` MCP tokens).

---

## Türkçe Özet — Kullanıcı Onaylı MCP Akışı

1. **Varsayılan Kapalı (`armed: false`):** Yapay zekâ istemcisi bağlandığında arka planda gizli kayıt başlatamaz.
2. **Yan Panel Onayı:** Ajan bir ekran görüntüsü veya kısa sekme kaydı istediğinde DevReel yan panelde hedef sekmeyi ve işlemi gösteren bir onay ekranı açar.
3. **Red veya Zaman Aşımı = İptal:** Onay verilmezse yakalama gerçekleşmez ve ajana açık ret/zaman aşımı döner.
4. **Token Kullanımı:** Free planda 25 MCP tokenı (kredi kartı gerekmez), Pro planda aylık 9,99 USD + vergi ile 500 MCP tokenı bulunur; manuel yerel yakalamalar her zaman `0` token kullanır.
