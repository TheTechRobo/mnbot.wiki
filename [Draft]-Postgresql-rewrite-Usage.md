# Job rules

Job rules are a powerful part of mnbot. They control crawl settings based on scope expressions you provide.

As an example:

```
# Queue all outlinks on a domain up to a depth of 5
<user> !rule [JOBID] rmatch(r"^https?://(www\.)?example\.org/") && item.level < 5 --accept

# ... except ones under a certain path (items already queued will be unaffected)
<user> !rule [JOBID] rmatch(r"^https?://(www\.)?example\.org/bad-path(/|$)") --reject

# ... but this specific page is fine!
<user> !rule [JOBID] rmatch(r"^https?://(www\.)?example\.org/bad-path/specific-page") --accept -n -10

# Mistakenly queued a bunch of pages? Skip them! (When they are disclaimed, their status will immediately be set to SKIPPED rather than be processed.)
<user> !rule [JOBID] rmatch(r"^https?://(www\.)?example\.org/whoops(/|$)") --skip --reject

# Some pages need some custom JavaScript...
<user> !rule [JOBID] rmatch(r"^https?://(www\.)?example\.org/reactjs-nonsense/") --accept --custom-js https://transfer.archivete.am/...
```

Most crawl settings can be managed by job rules. This even includes options like user agent.

Match expressions are handled by [CEL](https://cel.dev/). The priority of a rule is determined by its niceness; lower values take priority. If two rules share the same value, the order is settled by order of insertion (latest insertion wins).