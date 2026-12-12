# OnlyGains

**Train with a legend in your corner. Pick an iconic AI coach, get a workout plan built for you, and keep adjusting it in chat.**

🔗 **Live app:** [ai-assistant-lzcr-jp-1ced9df92add.herokuapp.com](https://ai-assistant-lzcr-jp-1ced9df92add.herokuapp.com/)

<p>
  <img height="180" alt="Choose your coach: six AI mentors" src="https://github.com/user-attachments/assets/f58f04db-daaf-4f2b-b28d-220fe66738ab" />
  <img height="180" alt="Set up your workout with a 3D mentor stage" src="https://github.com/user-attachments/assets/91bc8911-099b-4d1a-b2f0-4a6baad4aefc" />
</p>
<p>
  <img height="250" alt="Today's workout plan and weekly progress" src="https://github.com/user-attachments/assets/6e4cc77d-3cae-49eb-bb07-b2ce668e325a" />
  <img height="250" alt="Coach suggests a workout change to accept or reject" src="https://github.com/user-attachments/assets/9d3be86c-7bf0-432f-843a-f8e01b27dd04" />
</p>

## The problem

Generic workout plans ignore your equipment, schedule and level, and they are easy to quit. OnlyGains gives you a plan that fits your life and a coach with a personality, so you stay locked in.

## How it works

1. **Choose your coach:** six mentors, each with a specialty: Arnold “The Oak” (muscle building), David Goggins (endurance), Jonah Hill (fat loss), Master Yoda (mobility), Sonic (HIIT) and Mikasa Ackerman (strength).
2. **Build your plan:** pick a goal, fitness level, equipment, 1–7 training days and session length.
3. **Get a workout:** OpenAI generates the plan as JSON, which is stored on the workout plan.
4. **Chat with your coach:** messages are sent and rendered with Turbo Streams, in the mentor's voice.
5. **Fine-tune:** the coach can propose changes to your plan. You accept or reject each proposal, and the plan changes only if you accept.

## How the AI works

- `WorkoutGeneratorService` asks OpenAI for a workout plan as JSON and validates it before saving.
- `AiCoachService` answers chat messages using the mentor's system prompt (`db/mentor_prompts/`) and your plan profile as context. It is used while the plan has no generated workout yet.
- `WorkoutChangeProposalService` is used once a plan exists. It returns a reply plus an optional change proposal, stored as a `WorkoutChangeProposal` with status `pending`.
- The coach can call three tools: `find_exercise_alternatives`, `log_completed_workout` and `get_workout_logs`. A single reply allows at most three tool rounds.
- If the AI call fails, the user sees "Your AI coach is unavailable. Please try again." instead of a crash.

## Tech stack

- **Backend:** Ruby on Rails 8.1, PostgreSQL
- **Frontend:** Hotwire (Turbo, Stimulus), Bootstrap 5, SCSS, simple_form, importmap
- **3D mentor stage:** Three.js, with optional voice-overs from edge-tts and background music
- **AI:** OpenAI API (`openai` gem, Responses API), RubyLLM (configured, `ApplicationAgent`)
- **Data:** [ExerciseDB](https://oss.exercisedb.dev) via `ExerciseDbService`
- **Auth:** Devise
- **Testing and quality:** Minitest, Capybara, RuboCop, Brakeman, bundler-audit
- **Deployment:** Dockerfile and Kamal config (`config/deploy.yml` is still the template)

## Team

Built at Le Wagon Tokyo by a team of three:

- **Lance Roraldo:** data model, AI services and tools, chat
- **Lucas Kusamoto:** UI and UX polish, chat UI, onboarding, logo
- **Lucas Nepomuceno:** front-end pages, login and sign-up, 3D voice

## Run it locally

Requirements: Ruby 3.3.5, PostgreSQL.

```bash
git clone https://github.com/LZCR-JP/only_gains.git
cd only_gains
bundle install
bin/rails db:prepare
bin/rails db:seed
bin/dev
```

Create a `.env` file (copy `.sample.env`) with your own key:

```
OPENAI_API_KEY=your_key
```

Run the tests:

```bash
bin/rails test
```

## Demo

`db:seed` creates the six mentors, a demo user and two sample plans (Beginner Strength, Daily Mobility). Log in with:

- Email: `demo@onlygains.test`
- Password: `password`

The sample plans have no generated workout yet, so generating one and chatting need a working `OPENAI_API_KEY` with credits.

### Optional: mentor voice-overs

The 3D mentor stage speaks fixed quotes using [edge-tts](https://github.com/rany2/edge-tts) (free, no API key). Without it, the browser falls back to its built-in speech synthesis.

```bash
pip3 install --user edge-tts
bin/rails mentor_voices:warm
```

See `app/models/mentor_voice.rb` for details, including `EDGE_TTS_BIN` for a custom binary.

© 2026 Lance Roraldo, Lucas Kusamoto, Lucas Nepomuceno. All rights reserved. This code is shared for portfolio viewing only.
