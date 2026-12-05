**1. Create `src/modules/hello/hello.controller.ts`**

```ts
import { Controller, Get } from '@nestjs/common';
import { ApiTags } from '@nestjs/swagger';
import { Access } from '../auth/access.js';

/** Sample REST API: anyone may read it. */
@ApiTags('Hello')
@Controller('hello')
@Access('public')
export class HelloController {
  @Get()
  hello() {
    console.log('hello world from the back end');
    return { success: true, message: 'Hello from the API' };
  }
}
```

**2. Create `src/modules/hello/hello.module.ts`**

```ts
import { Module } from '@nestjs/common';
import { HelloController } from './hello.controller.js';

@Module({
  controllers: [HelloController],
})
export class HelloModule {}
```

**3. Edit the app module** (probably `src/app.module.ts`, the file that imports `GlossaryModule` on his branch). Add:

```ts
import { HelloModule } from './modules/hello/hello.module.js';

// inside @Module({ imports: [ ... ] }), add:
HelloModule,
```