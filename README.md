<p align="center">
  <img src="./docs/assets/osa-neon-city.svg" alt="OSA: graffiti i opancerzona osa nad neonowym miastem" width="1200" />
</p>

# OSA Agent Fleet Control Plane

**Prototyp konsoli Gemini ze strumieniowaniem odpowiedzi i widocznym stanem połączenia.**

Interfejs i warstwa serwerowa pokazują, jak odróżnić gotowość konfiguracji od właściwej odpowiedzi modelu.

## Co znajdziesz w tej wersji

- Widok rozmów i ustawień modeli w React.
- `GET /api/health` pokazuje stan konfiguracji; `POST /api/chat` strumieniuje odpowiedź SSE.
- Klucz Gemini jest konfigurowany po stronie serwera. Kod obsługuje anulowanie połączenia, ponowienia i model zapasowy.

## Pierwszy krok

`npm install`, potem `npm run dev` w prywatnym środowisku testowym. Zacznij od `/api/health` bez klucza. Dopiero konfiguracja serwerowa `GEMINI_API_KEY` umożliwia próbę modelu.

## Granice tego wydania

Nie jest to dowód działającej floty wielu agentów ani integracji z Company OS. Endpoint zdrowia nie potwierdza odpowiedzi dostawcy. Nie wystawiaj serwera z kluczem bez kontroli dostępu.

## Zajrzyj do kodu

- [`src/App.tsx`](./src/App.tsx)
- [`src/server/apiMiddleware.ts`](./src/server/apiMiddleware.ts)
- [`src/server/geminiService.ts`](./src/server/geminiService.ts)

---

**OsaTechGPT · Neon City** | [Portfolio](https://osatechgpt.dev)
