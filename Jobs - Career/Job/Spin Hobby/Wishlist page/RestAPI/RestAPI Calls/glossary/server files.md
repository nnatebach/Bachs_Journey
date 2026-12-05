### structure

``` graph
/spin-hobby-server/src/modules/glossary
├── dto
│   └── glossary.dto.ts
├── glossary.controller.ts
├── glossary.module.ts
└── glossary.service.ts
```

### glossary.controller.ts

```ts
import { Body, Controller, Get, HttpCode, Post } from '@nestjs/common';
import { ApiTags } from '@nestjs/swagger';
import { Access } from '../auth/access.js';
import { CreateGlossaryTermDto } from './dto/glossary.dto.js';
import { GlossaryService } from './glossary.service.js';

/** The collector's glossary for the shop: anyone may read it. */
@ApiTags('Glossary')
@Controller('glossary')
@Access('public')
export class GlossaryController {
  constructor(private readonly glossary: GlossaryService) {}

  /** Every term with its meaning, A to Z. */
  @Get()
  async list() {
    return { success: true, terms: await this.glossary.list() };
  }
}

/** Staff add terms to the glossary. */
@ApiTags('Admin: glossary')
@Controller('admin/glossary')
@Access('staff')
export class AdminGlossaryController {
  constructor(private readonly glossary: GlossaryService) {}

  /** Adds a term. Answers 409 when the term is already there. */
  @Post()
  @HttpCode(200)
  async create(@Body() dto: CreateGlossaryTermDto) {
    return { success: true, term: await this.glossary.create(dto.term, dto.meaning) };
  }
}
```

### glossary.module.ts

```ts
import { Module } from '@nestjs/common';
import { AdminGlossaryController, GlossaryController } from './glossary.controller.js';
import { GlossaryService } from './glossary.service.js';

/** The collector's glossary: terms shoppers meet on product pages, listed for everyone and added by staff. */
@Module({
  controllers: [GlossaryController, AdminGlossaryController],
  providers: [GlossaryService],
})
export class GlossaryModule {}
```

### glossary.service.ts

```ts
import { Injectable } from '@nestjs/common';
import { AppError } from '../../common/errors.js';
import { Db } from '../../database/db.service.js';
import type { GlossaryTermRow } from '../../database/rows.js';

const LIST_TERMS = 'select id, term, meaning from public.glossary_terms order by lower(term)';

/** The collector's glossary: words shoppers meet on product pages, with what they mean. */
@Injectable()
export class GlossaryService {
  constructor(private readonly db: Db) {}

  /** Every term, A to Z. */
  list() {
    return this.db.many<Pick<GlossaryTermRow, 'id' | 'term' | 'meaning'>>(LIST_TERMS);
  }

  /** Adds a term. A term that already exists (ignoring case and spacing) is refused, so nothing is listed twice. */
  async create(term: string, meaning: string) {
    const row = await this.db.one<Pick<GlossaryTermRow, 'id' | 'term' | 'meaning'>>(
      `insert into public.glossary_terms (term, meaning) values ($1, $2)
       on conflict (lower(btrim(term))) do nothing
       returning id, term, meaning`,
      [term, meaning],
    );
    if (!row) throw new AppError(`"${term}" is already in the glossary.`, 409);
    return row;
  }
}
```

### glossary.dto.ts

```ts
import { Text } from '../../../common/validation/decorators.js';

/** `POST /admin/glossary`: one new term. */
export class CreateGlossaryTermDto {
  /** The word or phrase, e.g. "Nendoroid" (80 characters at most). */
  @Text('term', 80)
  term!: string;

  /** What it means, in a sentence or two (1000 characters at most). */
  @Text('meaning', 1000)
  meaning!: string;
}
```

### How they work together?

### The analogy: a small restaurant

|Restaurant|File|
|---|---|
|The order slip customers fill out|`glossary.dto.ts`|
|The waiter at the counter|`glossary.controller.ts`|
|The chef|`glossary.service.ts`|
|The staff roster on the wall|`glossary.module.ts`|
|The pantry the chef takes ingredients from|the database (`Db`)|

Each person does one job. The waiter never cooks, the chef never talks to customers, and the roster doesn’t do any work. It only says who works here.

### What each file does

**`glossary.dto.ts` describes what a valid request looks like.** `CreateGlossaryTermDto` says an “add a term” request needs a `term` (80 characters at most) and a `meaning` (1000 at most). The `@Text(...)` decorator is his own validator, imported from `common/validation`. It checks the request before anything else runs, like a waiter refusing an order slip with blanks.

**`glossary.controller.ts` receives requests and passes them on.** `@Controller('glossary')` plus `@Get()` means “GET `/glossary` comes to me.” It does no real work. It calls `this.glossary.list()` and wraps the answer as `{ success: true, terms }`. In the second class, `@Post()` receives `@Body() dto`, the validated order slip, and calls `this.glossary.create(...)`. `@Access('public')` and `@Access('staff')` decide who may use each route.

**`glossary.service.ts` does the actual work.** It’s the only file that touches the database. `list()` runs a SQL `select`, and `create()` runs a SQL `insert`. If the term already exists, it throws a 409 error. It knows nothing about URLs or HTTP.

**`glossary.module.ts` registers the other three.** `controllers: [...]` lists the waiters and `providers: [GlossaryService]` lists the chef. NestJS only uses classes that are listed. Without this file, your routes don’t exist.

### How they connect

```
glossary.module.ts   "these belong together"
   ├── lists → glossary.controller.ts
   │              ├── uses → glossary.dto.ts      (to validate the request body)
   │              └── asks for → GlossaryService  (in its constructor)
   └── lists → glossary.service.ts
                  └── asks for → Db                (in its constructor)
```

The links work like this:

- **Controller → DTO:** the controller imports the DTO and uses it as the type of `@Body() dto`. NestJS runs the DTO’s checks before the method starts.
- **Controller → Service:** the controller never creates the service. Its constructor says `private readonly glossary: GlossaryService`, which means “I need a chef.”
- **Module → Service:** NestJS finds that chef because the module lists `GlossaryService` under `providers`. This is called dependency injection. You declare what you need, and NestJS builds it and hands it over.
- **Service → Db:** the same trick. The service’s constructor asks for `Db`. It isn’t listed in `GlossaryModule`, so it probably comes from a shared database module available everywhere. I haven’t seen that file, so that part is my inference.

#### One request, start to finish

A staff member adds a term:

1. The front end sends `POST /admin/glossary` with `{ term, meaning }`.
2. **Module:** because `AdminGlossaryController` is listed, NestJS knows to send this URL to it.
3. **Access check:** `@Access('staff')` checks the token.
4. **DTO:** the body is checked against `CreateGlossaryTermDto`. A bad body is rejected here.
5. **Controller:** `create()` calls `this.glossary.create(dto.term, dto.meaning)`.
6. **Service:** it runs the SQL `insert`. A duplicate throws a 409.
7. **Back up:** the row returns to the controller, which sends `{ success: true, term }`.

#### Test yourself

1. Why doesn’t the controller write SQL?
2. What would break if `GlossaryService` were missing from `providers`?
3. Where does the “term is too long” rejection happen, and which file defines the limit?
4. Why does the service know nothing about URLs?

If you can answer those four in your own words, you understand the module.

#### Why this matters for your notes page

You’ll create the same four files in `src/modules/notes/`, plus a row type, a database table, and a registration line in the app module. Each file keeps the same job:

- `notes.dto.ts`: what a note request must contain
- `notes.controller.ts`: the route
- `notes.service.ts`: the SQL
- `notes.module.ts`: the roster