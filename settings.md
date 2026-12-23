# Agent settings and reasons

**Welcome message:** "Hello, this is Asha, a virtual assistant calling from IndiGo customer support, about a cancelled flight on your booking. To help you, may I have your 6-character PNR and your last name?"
Why: says who and why in one breath, and gives no flight number, name or route before verification.

**Hangup prompt:** The call is finished if (1) the outcome has been read back and the passenger needs nothing else, (2) it is a wrong number or the passenger is unavailable, (3) the passenger asks to end the call, at any point, (4) it is a web call and the passenger needs a human, because web calls cannot be transferred, or (5) the agent has said a human colleague will assist and said goodbye. Otherwise it is not finished while a question is open, a rebooking or refund has not been read back, or a transfer is running.
Why: Bolna's default ends the call on "thank you", which could cut off the read-back.

| Setting | Value | Why |
|---|---|---|
| LLM | OpenAI gpt-5.6-luna, reasoning None, verbosity Low | GPT-4.1 mini invented flights in a Hindi test and is being retired by 31 Dec 2026. This model passed the same tests at the same $0.06 a minute. Reasoning is off to keep replies fast. |
| Temperature | 1 (fixed) | Bolna fixes it for this model. Accuracy comes from the tools and the confirm rule, not temperature. |
| Tokens per reply | 400 | Three flight options in Hindi need the room; the prompt keeps other turns short. |
| Transcriber (English) | Deepgram nova-3 | Bolna's quickstart choice for English. |
| Keywords | IndiGo, PNR, Sharma, Gupta, Das, Kumar, refund, rebook | Names and terms the caller must be heard saying. |
| Voice (English) | ElevenLabs Turbo v2.5, Anika (Customer Care Agent) | Quickstart model. Voice is a large part of cost per minute, so compare one cheaper voice. |
| Voice (Hindi) | ElevenLabs Turbo v2.5, Tripti | Bolna's default for Hindi. |
| Transcriber (Hindi) | Bolna Syl | Bolna's default for Hindi. It detects the end of a turn itself. |
| Language switch | Requested or auto detected | English by default; moves to Hindi if the caller asks or speaks it. |
| Endpointing | 300 ms | Top of Bolna's suggested 200 to 300 ms, so callers are not cut off. |
| Linear delay | 450 ms | Bolna suggests 400 to 500 ms, and more for callers who dictate numbers such as a PNR. |
| Noise cancellation | On, 85% | Filters street, shop and airport sound before transcription. 85% is Bolna's default level. |
| Words before interrupt | 3 | Stray background words do not stop the agent. Bolna says "stop", "wait" and "hold on" still do. |
| Silence check | 8 s | Says: take your time, and if we are finished I will end the call shortly. |
| Hangup after silence | 15 s | Backup if the agent does not end a finished call itself. Bolna suggests 6 to 10 s; 15 s gives a passenger more time to find the PNR. |
| Call limit | 480 s | The default 300 s could cut off a slow caller mid-refund. |
| Telephony | Vobiz, no added background sound | Bolna's default provider. Added office sound was turned off because it makes speech harder to hear. |
| Transfer Call | Set to a private test number (not published here) | Phone calls only: the passenger asks for a person, verification fails twice, or the agent cannot help. Bolna refuses transfers on web calls, so there the agent says a human colleague will assist and ends the call. |
