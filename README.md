# Flight rebooking voice agent

An outbound voice agent, built on [Bolna](https://www.bolna.ai), that calls a passenger whose flight was cancelled. It checks who they are, then moves them to a new flight or raises a full refund. It speaks English and Hindi.

**Try it:** https://flight-rebooking-voice-demo.vercel.app/ (allow the microphone, then use one of the test bookings on the page)

> This is a Mesa School of Business class project, based on an IndiGo case study. It is not run by or connected to IndiGo. All bookings are made-up test data.

## What it does

1. Says who it is and why it is calling, without giving any booking details.
2. Asks for the PNR and last name, and shares nothing until they match.
3. Explains the cancellation and offers only flights that have free seats.
4. Rebooks or refunds only after a clear yes. It never does both on one call.
5. Reads back the result, then ends the call.
6. Hands over to a person when the passenger asks, when two checks fail, or when it cannot help.

## Architecture

```mermaid
flowchart LR
    P[Passenger<br/>phone or web call] <--> B[Bolna<br/>call handling and noise cancellation]
    B --> S[Speech to text<br/>Deepgram nova-3, English<br/>Bolna Syl, Hindi]
    S --> L[Language model<br/>OpenAI gpt-5.6-luna<br/>with prompt.md]
    L --> V[Text to speech<br/>ElevenLabs Turbo v2.5]
    V --> B
    L <--> T[Four tools]
    T <--> A[(Class airline API<br/>test data)]
    L -->|asks for a person,<br/>phone calls only| H[Human colleague]
```

| Tool | When the agent uses it |
|---|---|
| [`get_booking`](tools/get_booking.json) | After it has a 6-character PNR and a last name |
| [`get_alternative_flights`](tools/get_alternative_flights.json) | After the booking is found and is cancelled |
| [`rebook_flight`](tools/rebook_flight.json) | After a clear yes to one named flight |
| [`refund_booking`](tools/refund_booking.json) | After the passenger refuses the flights and says a clear yes to a refund |

Bolna's own Transfer Call and end-call tools handle the handoff and the hang-up.

## Files

| File | What it is |
|---|---|
| [prompt.md](prompt.md) | The final agent prompt |
| [settings.md](settings.md) | Every setting, with the reason for it |
| [tools/](tools) | The four tool definitions |
| [tests/test-log.md](tests/test-log.md) | All test results, failures and fixes |
| [tests/eval-set.xlsx](tests/eval-set.xlsx) | The same results as a spreadsheet |
| [demo-page/index.html](demo-page/index.html) | The web call page |

## Setup

You need a Bolna account with credit and a key for the class airline API.

1. In Bolna, create an agent from scratch. Paste in [prompt.md](prompt.md), and the welcome message and hang-up prompt from [settings.md](settings.md).
2. Set the model, voices, languages and call settings listed in [settings.md](settings.md).
3. In the Tools tab, add each file from [tools/](tools) with "Write manually". Replace `<CLASS_API_KEY>` with your key inside Bolna only.
4. Add Bolna's Transfer Call tool with the phone number of your human colleague.
5. Save the agent and test it with "Chat with agent". Use `SB7K2P` and `Sharma`, choose option 1, then say yes.
6. For the web page, create a web call key in Bolna. Put it and your agent ID into [demo-page/index.html](demo-page/index.html), then host the page on any static site.

No keys or phone numbers are stored in this repository.

## Test results

All tests were run on 23 December 2026 against the live class API. **Chat and voice results are separate, because a chat pass does not prove that a voice call works.**

### Text chat: 22 tests

| Result | Count |
|---|---|
| Passed | 20 |
| Partly run | 1 (the transfer after two failed checks was not tried on a phone) |
| Not run | 1 (slow tool, because the test data has no slow record) |

One of the 20, asking for a person, was also proven on a phone call. The tool error test ran only on the first model, GPT-4.1 mini. Median reply time in chat was 2.1 seconds, over 31 replies.

### Voice and phone: 8 calls

| Time | Call | Result |
|---|---|---|
| 11:33 AM | Web, English rebooking | Passed. It stayed on the line after goodbye. |
| 11:45 AM | Web, full flight and a vague answer | Booking passed. The agent's own hang-up was not proven. |
| 11:52 AM | Web, Hindi refund | **Failed.** The last name was sent in Hindi script, so it did not match. |
| 12:00 PM | Web, failed checks, then asks to end the call | **Failed** to end the call on request. No booking details were shared. |
| 12:21 PM | Phone, nothing said | Connected. Nothing else was tested. |
| 12:42 PM | Phone, voicemail | Passed. The agent ended the call itself. |
| 12:49 PM | Phone, asks for a person | Transfer started, but nobody answered. |
| 12:51 PM | Phone, asks for a person | **Passed.** The transfer got through. |

Both failures were fixed and passed in chat, but were **not repeated by voice**. The median delay was 0.6 to 0.7 seconds, from the finished transcript to the agent's first audio. That leaves out the pause used to detect the end of speech, and network time. Turns with an API lookup took about 4.4 to 7.7 seconds to reach the full answer.

## Known limits

- **Noise:** noise cancellation and prompt rules are in place, but were tested only with typed noise.
- **Web calls cannot transfer.** The agent says a human colleague will assist, then ends the call.
- **Short ring time on transfer:** both transferred calls ended about 15 seconds after the transfer started, which matches the 15-second silence limit. For a pilot, raise it to about 40 seconds and test again.
- **Not tested by voice:** a completed Hindi call, ending the call on request, and interrupting the agent.

## How it was made

Built with help from Claude, an AI assistant, as the exam allows.
