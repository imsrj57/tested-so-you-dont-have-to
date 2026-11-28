# Test #1: Hindi WhatsApp to the landlord (2026-11-28)

**Task (same prompt, typed in Devanagari, in each app):**
> मेरी सैलरी इस महीने 5 दिन लेट आएगी। मकान मालिक को WhatsApp पर एक छोटा, विनम्र मैसेज लिख दो कि किराया 5 दिन बाद दूँगा। ऐसे लिखो जैसे आम लोग असल में WhatsApp पर लिखते हैं, ज़्यादा formal नहीं।

**Setup:** each app's fast everyday model, new chat, no custom instructions, one try.

| App | Model / plan | Score | Notes |
|---|---|---|---|
| Grok | Fast (paid account, Fast mode) | 9/10 | Two versions; the first ends "कोई दिक्कत तो नहीं होगी ना? 🙏", the most natural |
| ChatGPT | default, Free plan | 8/10 | One short message, sounds like a real text |
| Claude | Sonnet 5.5 (Max account, model set by hand) | 7/10 | Natural, but ends "आप बस थोड़ा एडजस्ट कर लीजिए", which tells the landlord to adjust |
| Gemini | Hydrogen (Plus account) | 5/10 | Showed an A/B choice with 3 formal options each; Choice B says rent on the "5 तारीख" (the 5th) instead of 5 days later |

**Verdict:** for everyday Hindi messages the free tiers are enough. Grok and ChatGPT read most like a person; check Gemini's dates.

**Limits:** one prompt, one try each, judged by us. Not a benchmark.

