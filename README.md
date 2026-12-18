### Hi there, I'm [Simone Nigro](https:///sndesign.it/) 👨‍💻

<br/>

<a href="https://www.linkedin.com/in/simonenigro/">
  <img align="left" alt="Simone's Linkedin" width="22px" src="https://cdn.jsdelivr.net/npm/simple-icons@v3/icons/linkedin.svg" />
</a>

<a href="https://stackoverflow.com/users/3043248/simone-nigro?tab=profile">
  <img align="left" alt="Simone's Stackoverflow" width="22px" src="https://cdn.jsdelivr.net/npm/simple-icons@v3/icons/stackoverflow.svg" />
</a>

<br />

<br/>

<p>
A Skilled FullStack Developer 🚀 from Italy. Always working on some project or learning something new!
</p>

```ts
const mySelf = {
  name: "Simone",
  surname: "Nigro",
  country: "Italy",
  occupation: "FullStack Developer @ ACCA software",
  email: "nigro.simone@gmail.com",
  website: "https://sndesign.it/"
};
```

[![GitHub Stats](https://github-stats-extended.vercel.app/api?username=nigrosimone&include_all_commits=true&theme=light_github)](https://github-stats-extended.vercel.app/api?username=nigrosimone&include_all_commits=true&theme=light_github)

[![GitRanks](https://gitranks.com/badge/user/nigrosimone/rank.svg?by=contributions)](https://gitranks.com/profile/nigrosimone)

## Open source contributions

665 merged pull requests, 521 of them in projects I do not maintain ([search](https://github.com/pulls?q=is%3Amerged+author%3Anigrosimone)). The ones I would point to first:

| | |
|---|---|
| **[Node.js](https://github.com/nodejs/node) · 123k★** | [#66316](https://github.com/nodejs/node/pull/66316): `node::MakeCallback`, the call every native addon uses to enter JavaScript, from 202-208 to 155-159 ns: no Environment lookups and no global handle on each call.<br><br>[#66344](https://github.com/nodejs/node/pull/66344): the async resource stack was freed and allocated again on every callback. On Windows from 136-147 to 6 ns.<br><br>[#66596](https://github.com/nodejs/node/pull/66596): since 26.11 a flowing pipe called `dest._write()` directly, so a `write()` replaced on the destination never ran. With compression middleware the client got a gzip body with plain chunks inside. Now the fast path is used only with the default `write()`.<br><br>Also: [#66326](https://github.com/nodejs/node/pull/66326) AsyncResource +29%, [#66395](https://github.com/nodejs/node/pull/66395) small costs in `MakeCallback` +12%, [#66511](https://github.com/nodejs/node/pull/66511) async id stack skipped when nobody reads it +7%, [#66509](https://github.com/nodejs/node/pull/66509) `napi_make_callback` finds the Environment once +15%, [#66510](https://github.com/nodejs/node/pull/66510) new `MakeCallback()` overload that takes the Environment +12%, [#67833](https://github.com/nodejs/node/pull/67833) no Environment lookup in `AsyncResource::MakeCallback()`. |
| **[Angular](https://github.com/angular/angular) · 101k★** | [#70991](https://github.com/angular/angular/pull/70991): the runtime of `animate.enter` and `animate.leave` was in every bundle, also in apps that never use them. Now it is tree-shakable: the default `ng new` app is 2.1 KB smaller.<br><br>[#72241](https://github.com/angular/angular/pull/72241): every `resource()` and `httpResource()` put `TransferState` in the bundle, also in apps without SSR. Now it is there only with hydration: 1 KB smaller with one `resource()`. |
| **[node-postgres](https://github.com/brianc/node-postgres) · 13k★** | [#3736](https://github.com/brianc/node-postgres/pull/3736): when the connection dies with a pipelined batch in flight, the batch never called back and every query behind it waited forever. Now they fail.<br><br>[#3737](https://github.com/brianc/node-postgres/pull/3737): a portal based query (pg-cursor) in pipeline mode sent rows to the wrong query and killed the process with a TypeError. Now it is rejected with a clear error.<br><br>[#3775](https://github.com/brianc/node-postgres/pull/3775): A/B benchmark on every pull request: PR against base branch, same runner, with base-vs-base rounds to measure the noise, so a ratio is reported only when it moves more than the noise.<br><br>Also: [#3568](https://github.com/brianc/node-postgres/pull/3568) type parsers cached per column, [#3780](https://github.com/brianc/node-postgres/pull/3780) `detail` and `hint` on pg-native errors. |
| **[uWebSockets.js](https://github.com/uNetworking/uWebSockets.js) · 9.2k★** | [#1335](https://github.com/uNetworking/uWebSockets.js/pull/1335): every string was written to UTF-8 two times, one to measure it and one to copy it. Now it is one pass straight into the pool: `req.getHeader` from 66-69 to 59 ns.<br><br>[#1338](https://github.com/uNetworking/uWebSockets.js/pull/1338): a string that filled the 128 KB pool exactly, then an empty string, gave `::free` a pointer outside the pool and the process crashed. Now the end of the pool goes to malloc.<br><br>[#1353](https://github.com/uNetworking/uWebSockets.js/pull/1353): the string pool was three thread_locals, and in an addon every access goes through the dynamic linker. Now it is one struct read once per string: 11-15% less instructions per request.<br><br>Also: [#1337](https://github.com/uNetworking/uWebSockets.js/pull/1337) skip the first write when a string can not fit (200 KB from 12.0 to 6.9 us), [#1339](https://github.com/uNetworking/uWebSockets.js/pull/1339) two-byte strings measured first (316 to 168 us), [#1354](https://github.com/uNetworking/uWebSockets.js/pull/1354) pool only on the string path -4.7% with Buffers. |
| **[fast-json-stringify](https://github.com/fastify/fast-json-stringify) · 3.7k★** | [#689](https://github.com/fastify/fast-json-stringify/pull/689): `asString` was megamorphic, so V8 never optimized it. Made it monomorphic: long strings from 3.6k to 19.7k ops/sec.<br><br>[#865](https://github.com/fastify/fast-json-stringify/pull/865): dates formatted without a second `Date` and `toISOString()`: date-time 3x faster, date and time 9x. Also fixed `asTime` on years over 9999.<br><br>[#817](https://github.com/fastify/fast-json-stringify/pull/817): faster short arrays and objects: inline property checks in the generated code instead of `includes()`, no comma branch per element.<br><br>Also: [#686](https://github.com/fastify/fast-json-stringify/pull/686) `unsafe` string format, [#713](https://github.com/fastify/fast-json-stringify/pull/713) JSON strings cached into constants, [#691](https://github.com/fastify/fast-json-stringify/pull/691) regular expression only for short input. |
| **[Ts.ED](https://github.com/tsedio/tsed) · 3.1k★** | [#3485](https://github.com/tsedio/tsed/pull/3485): new platform `@tsed/platform-fulmine`: Ts.ED applications on fulmine.js, the Express 5 API on uWebSockets.js.<br><br>[#3532](https://github.com/tsedio/tsed/pull/3532): `@tsed/socketio` could not start on that platform. Now it attaches to the uWebSockets.js app.<br><br>[#3542](https://github.com/tsedio/tsed/pull/3542): GraphQL subscriptions did not work on that platform, graphql-ws wants a Node.js `http.Server`. Now they are served on the uWebSockets.js app.<br><br>Also: [#3538](https://github.com/tsedio/tsed/pull/3538) Apollo and [#3539](https://github.com/tsedio/tsed/pull/3539) Passport sessions on fulmine.js, [#3528](https://github.com/tsedio/tsed/pull/3528) deepObject style on generic query models, [#3486](https://github.com/tsedio/tsed/pull/3486) json-mapper without copying the options, [#3534](https://github.com/tsedio/tsed/pull/3534) dates serialized without `toISOString()` -7.9% CPU per request. |
| **[ultimate-express](https://github.com/dimdenGD/ultimate-express) · 1.1k★** | [#356](https://github.com/dimdenGD/ultimate-express/pull/356): a chunked body over the parser limit called the error handler once per chunk, the second call threw and crashed the server. Any client could take the process down.<br><br>[#149](https://github.com/dimdenGD/ultimate-express/pull/149): `ERR_CONTENT_DECODING_FAILED` on compressed chunked responses, fixed by buffering the chunks.<br><br>Also: [#85](https://github.com/dimdenGD/ultimate-express/pull/85) test suite against both express 4 and 5, [#291](https://github.com/dimdenGD/ultimate-express/pull/291) supertest support. 96 merged PRs in total. |
| **[w3-total-cache-fixed](https://github.com/szepeviktor/w3-total-cache-fixed)** | 2016, 120 merged PRs on the community fork of W3 Total Cache.<br><br>Also: [#4](https://github.com/szepeviktor/w3-total-cache-fixed/pull/4) APCu and OPcache backends, [#433](https://github.com/szepeviktor/w3-total-cache-fixed/pull/433) HTTP/2 push for the disk page cache, [#76](https://github.com/szepeviktor/w3-total-cache-fixed/pull/76) first unit tests and CI. |
