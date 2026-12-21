Produce an incident triage of every request the Cloudflare edge blocked on the zone the Cloudflare token reads (its first zone) in the last 7 days, with one finding per source IP for the 10 enriched IPs (the prior-containment IPs seen this period, then the IPs with the most events), every other IP listed by name, and a containment list, written by the platform from the brief's DISPOSITION SPEC, for a person to approve.

SOURCE DATA: platform-written

NUMBERS RULE (applies to every role): every number in the report — counts, totals, per-IP, per-ASN, per-rule and per-cluster figures, containment status — must be a value returned by the cloudflare-service call in step 1 (or by an enrichment service in step 2, or by a step-3 aggregate), quoted, never recomputed or counted by hand. If a number you want is not in the returned JSON, write "not computed" rather than working it out. Summary sentences restate returned totals; they never add rows up. No subtraction, sum, difference, ratio, percentage, rate, average, hand count of list items or unit conversion on returned values (quote spanSeconds, eventSpanSeconds and windowSeconds in seconds exactly as returned, never as minutes, hours or days; the report period itself may be named as the task does, "the last 7 days", with period.since and period.until), and no sentence about timing or similarity between different IPs that no returned field states: "the other N IPs", "the remaining N events" are returned fields (priorContainmentSummary, topClusterSummary) — quote them. The same holds for every comparison: how many ASNs or days a rule, cluster or IP spans, how long it lasted, which IP had the most or fewest events, whether IPs share a prefix, whether they requested the same paths, which listed IPs were not seen — each is a returned field (spanSeconds, days, daysWithEvents, dayGapsDays, everyNDays, sameTimeOfDayAcrossDays, timeOfDayRangeUTC, distinctAsns, eventsRank, eventsRankGroups, extremes, sharedPrefixes, ipv4Prefixes, pathSetGroups, identicalPathSetIps, listedNotSeenIps); quote the field, never judge it from timestamps or lists yourself. A tie in events is stated only by quoting its `eventsRankGroups` row (eventsRank, events, ipCount, ips); whether IPs share a /16 or /24 prefix, only by quoting `sharedPrefixes.by16` and `sharedPrefixes.by24` (`[]` means no shared prefix — quote it as returned). Enrichment results (GreyNoise, AbuseIPDB, InternetDB) are counted and ranked by the hub in step 3 (ENRICHMENT AGGREGATES): any count, share ("N of M"), group, ranking, highest/lowest, "none", "only", "both" or "neither" over enrichment results is stated ONLY by quoting a step-3 aggregate field (name it, e.g. `A-ABUSE-RANK rows[0].reports`), never from the per-IP results by hand. A share ("N of M") quotes N and M from the same step-3 aggregate's returned fields, each with its field name (for example `A-GN-OBSERVED rows[0].ips` 3 of `totals.inputItems` 5), or from the platform's coverage line described next; M is never the length of enrichIpList, enrichIpv4List or ips, or any other count a role forms. Which IPs a service was sent, and how many, is stated only by quoting the platform's coverage line for that service, printed under the coverage table (`S<n> <service> coverage: sent N of enrichIpList M; returned …; not returned …; not sent …`): its numbers with its own words and its IPs as listed. That line is written by the platform, not counted by a role, so the step-3 rule above does not apply to it. Never count the coverage table's rows or the IPs you were given; you may also name the IPs, point to the coverage table, or quote that service's aggregate `totals.inputItems` with its field name. A comparison no step-3 aggregate returns — for example which IP has the most or fewest open ports, or anything across two services — is never stated: name the IPs and quote each IP's own value instead; a total a service itself returned may be quoted with its field name. Suggested dispositions and their counts are written by the platform in its own sections (PLATFORM-WRITTEN SECTIONS); no role counts IPs by suggestion. No cadence word (daily, weekly, nightly, hourly, every other day) anywhere: a repeat is described only by its returned days and, where it is not null, everyNDays ("every 2 days"; when it is 1, "on consecutive days"); a time-of-day pattern only where sameTimeOfDayAcrossDays is true, as "at <timeOfDayRangeUTC> UTC on <days>". The opening Summary restates facts already given in the report with the same values and words; a summary adds no new count, cadence, ranking or comparison.

PLAIN WORDS (applies to every role; the reviewer treats any breach as a blocking error): describe things only by their returned fields and values. No proportion or size words (majority, most, bulk, overwhelming, few, handful, low-volume, high-volume) — quote the numbers. No intent or behaviour words of your own (probe, probing, scanning, targeting, campaign, aggressive, reconnaissance, low-and-slow) — quote the paths, actions and sources, and quote a service's own words only as its returned text. No rhythm or pattern words (periodic, regular, recurring, burst, cadence) — quote days and, where it is not null, everyNDays. No comparison adjectives (comparatively, unusual, notable, significant, lowest, highest) unless a returned field states that comparison (eventsRank, extremes). Request paths and user agents are quoted exactly as returned, escapes and '...[+N chars]' markers included: never decode, complete or explain them, and never name what a path contains (no technique, exploit, payload or language names). Interpretation belongs only in the suggested disposition, which cites its rule id and the quoted values it rests on.

SUMMARY RULE (applies to every role): the Summary and every other section a role writes name the IPs, items and suggestions they refer to. A count of them appears only immediately beside the full list it counts ("two IPs — 203.0.113.10 and 203.0.113.20") or, where a returned field holds that number, quoted with its field name; a count on its own ("the remaining four", "six items") is never written.

1. EVENTS — ONE call: services(action:'call', targetService:'cloudflare-service', tool:'execute', arguments:{ code: <the code block below, sent exactly as written> }). Do not edit, shorten or reformat the code: it already obeys the hub's call-gate rules. It returns: priorContainment (one row per IP in the code's PRIOR list — the addresses a person approved for containment earlier: seenThisPeriod, eventsThisPeriod, blockedBy (up to 3), blockedByNotListed), priorContainmentSummary (listedIps, listedSeenThisPeriod, listedSeenIps, listedNotSeenThisPeriod, listedNotSeenIps, eventsFromListedIps, notListedIps, notListedIpList (up to 4), notListedIpListNotShown, eventsFromNotListedIps), topClusterSummary (key, events, eventsOutsideTopCluster, ipsOutsideTopCluster), zone, period (since, until, windowSeconds, firstEvent, lastEvent, eventSpanSeconds, utcDatesWithEvents), totals (events, capped, distinctIps, ipv4Ips, ipv6Ips, distinctRules, distinctPaths, distinctAsns, distinctCountries — every total is over ALL events and ALL IPs, not only the IPs in `ips`), byAction, bySource, byCountry (events per country, the 3 countries with the most events; byCountryNotShown), byCountryIps (distinctIps and ips per country, 3 rows; byCountryIpsNotShown), byDay, byAsn (also distinctRules, distinctClusters; 3 rows, byAsnNotShown), byRule (3 rows, byRuleNotShown) and clusters (ASN | source | rule; 3 rows, clustersNotShown) — each byAsn, byRule and clusters row with events, distinctIps, ips, ipsNotListed, distinctPaths, distinctAsns, asns, asnsNotListed, actionCounts, first, last, spanSeconds, daysWithEvents, days (byRule also source and ruleName) —, extremes (mostEvents and fewestEvents: events, ipCount, ips, ipsNotListed), eventsRankGroups (one row per eventsRank, in rank order: eventsRank, events, ipCount, ips, ipsNotListed; at most 12 rows — when there are more, the first 11 and the last, with eventsRankGroupsNotShown rows between them not shown), sharedPrefixes (by16 and by24: only the prefixes that hold more than one IP, each with ipCount, ips, ipsNotListed; 3 rows each, by16NotShown, by24NotShown), ipv4Prefixes (by16 and by24: the prefixes with the most IPs, each with ipCount, ips, ipsNotListed; 3 rows each, by16NotShown, by24NotShown), pathSetGroups (IPs that requested exactly the same set of paths: ipCount, ips, ipsNotListed, distinctPaths; 3 rows, pathSetGroupsNotShown), topPaths (6 shown, notShown; every request path, user agent, ASN name and custom rule name in the result is returned already escaped — each character outside printable ASCII, and each double quote and backslash, as the six characters \uXXXX — and cut, paths at 80 characters, user agents at 40, ASN names at 32 and rule names at 24, with a returned '...[+N chars]' marker), customRulesError, enrichIpList and enrichIpv4List (the IPs sent to the enrichment services: only the IPs in `ips`, never all IPs), ips (the 10 enriched IPs: the prior-containment IPs seen this period first, in events order — at most 10 of them, the rest in ipsNotShown — then the IPs with the most events, ties broken by first event, 10 in all; one row each: version, events, eventsRank (1 = most events; ties share a rank, over ALL IPs), country, asn, asnName, actions, actionCounts, sources, sourceCounts, distinctRules, rules (up to 3), rulesNotListed, distinctPaths, topPaths (up to 4), agents (up to 1), first, last, spanSeconds, daysWithEvents, days, dayGapsDays (days between successive dates with events), everyNDays (the gap when there are three or more dates and every gap is equal, else null), sameTimeOfDayAcrossDays (three or more dates, and the first and last minute-of-day of all its events at most 10 apart), timeOfDayRangeUTC (only when sameTimeOfDayAcrossDays is true, else null: the time, or the range of times, of day; one time when every event fell in the same minute), identicalPathSetIps (up to 4), identicalPathSetIpsNotListed), and ipsNotShown (every IP not in `ips`: count, events, rows — up to 20, in events order, each with ip, events, eventsRank, country, asn, asnName, sources — and rowsNotShown). Every list in the result is capped so the result stays under the service's size limit in any week (an answer over it is cut by the service with a '--- TRUNCATED ---' marker, which drops rows the platform needs): a `…NotShown` field is the number of rows of a list that are not shown, and a row's `…NotListed` field the number of its IPs, ASNs or rules not listed in it (ipCount, distinctIps, distinctAsns, distinctRules and count keep the full numbers). The service returns it as ONE compact JSON line (no indentation, so it is short enough to read in full): that line IS the returned object; quote its fields by name. The platform keeps the returned object and shows it to every later role as the source data (HANDOFF FORMAT); no role passes it on. If the call fails, say so plainly and stop; do not rebuild the numbers another way. The Acquirer's own task brief carries this code and everything else it needs: it does not re-read this parent task.

HANDOFF FORMAT (mandatory, every role): the platform keeps the result of every service call this run makes and shows it to each later role as the source data; it also places it in the report as the last section, "Source totals (as returned)" (PLATFORM-WRITTEN SECTIONS). No role writes, copies, rebuilds or points to a service result in its own output — no SOURCE BLOCK, no "Source totals" section, no code block holding a result, whole or in part. Each role's output ends with its own last section; a role quotes a value from the source data with its field name, as the NUMBERS RULE says.

```js
async () => {
  const PRIOR = ['192.0.2.45','198.51.100.23'];
  const z = await cloudflare.request({method:'GET', path:'/zones?per_page=20'});
  const zone = z.result[0];
  const until = new Date().toISOString();
  const since = new Date(Date.now() - 7*24*3600*1000 + 60000).toISOString();
  const q = 'query { viewer { zones(filter:{zoneTag:"' + zone.id + '"}) { firewallEventsAdaptive(limit:1000, filter:{datetime_geq:"' + since + '", datetime_leq:"' + until + '"}, orderBy:[datetime_ASC]) { action source clientIP clientCountryName clientAsn clientASNDescription clientRequestPath userAgent datetime ruleId } } } }';
  const r = await cloudflare.request({method:'POST', path:'/graphql', body:{query:q}});
  const ev = (r.viewer ? r : (r.data || r)).viewer.zones[0].firewallEventsAdaptive;
  const ruleName = {}; let rulesError = null;
  try { const rs = await cloudflare.request({method:'GET', path:'/zones/' + zone.id + '/rulesets'}); for (const s of rs.result) { if (s.phase !== 'http_request_firewall_custom') continue; const full = await cloudflare.request({method:'GET', path:'/zones/' + zone.id + '/rulesets/' + s.id}); (full.result.rules || []).forEach(function (cr) { ruleName[cr.id] = 'custom rule "' + safe(cr.description || cr.id, 24) + '" (' + cr.action + (cr.enabled ? '' : ', disabled') + ')'; }); } } catch (e) { rulesError = String(e).slice(0, 160); }
  function safe(p, n) { const m = n || 80; const s = String(p).replace(/[^\x20\x21\x23-\x5b\x5d-\x7e]/g, function (c) { return '\\u' + ('000' + c.charCodeAt(0).toString(16)).slice(-4); }); return s.length > m ? s.slice(0, m) + '...[+' + (s.length - m) + ' chars]' : s; }
  function bump(o, k) { o[k] = (o[k] || 0) + 1; }
  function secs(a, b) { return Math.round((Date.parse(b) - Date.parse(a)) / 1000); }
  function hhmm(m) { return ('0' + Math.floor(m / 60)).slice(-2) + ':' + ('0' + (m % 60)).slice(-2); }
  function gaps(d) { const g = []; for (let i = 1; i < d.length; i++) g.push(Math.round((Date.parse(d[i]) - Date.parse(d[i - 1])) / 86400000)); return g; }
  function everyN(d) { const g = gaps(d); if (g.length < 2) return null; return g.every(function (v) { return v === g[0]; }) ? g[0] : null; }
  function grp() { return {events:0, ips:{}, paths:{}, asns:{}, days:{}, actions:{}, first:null, last:null}; }
  function add(g, e) { g.events++; g.ips[e.clientIP] = 1; g.paths[e.clientRequestPath] = 1; g.asns['AS' + e.clientAsn] = 1; g.days[e.datetime.slice(0, 10)] = 1; bump(g.actions, e.action); if (!g.first) g.first = e.datetime; g.last = e.datetime; }
  const byAction = {}, bySource = {}, byCountry = {}, byDay = {}, ips = {}, paths = {}, ruleIds = {}, clusters = {}, asnRules = {}, asnGroups = {}, countryIps = {};
  ev.forEach(function (e) {
    e.clientASNDescription = safe(e.clientASNDescription, 32);
    bump(byAction, e.action); bump(bySource, e.source); bump(byCountry, e.clientCountryName); bump(byDay, e.datetime.slice(0, 10));
    const k = e.clientIP; const rk = e.ruleId || '(none)';
    if (!ips[k]) ips[k] = {ip:k, events:0, country:e.clientCountryName, asn:e.clientAsn, asnName:e.clientASNDescription, actions:{}, sources:{}, paths:{}, rules:{}, agents:{}, days:{}, minuteMin:1440, minuteMax:-1, first:e.datetime, last:e.datetime};
    const x = ips[k]; x.events++; bump(x.actions, e.action); bump(x.sources, e.source); bump(x.paths, e.clientRequestPath); x.rules[rk] = 1; x.agents[e.userAgent || '(none)'] = 1; x.days[e.datetime.slice(0, 10)] = 1; const mod = Number(e.datetime.slice(11, 13)) * 60 + Number(e.datetime.slice(14, 16)); if (mod < x.minuteMin) x.minuteMin = mod; if (mod > x.minuteMax) x.minuteMax = mod; x.last = e.datetime;
    if (!paths[e.clientRequestPath]) paths[e.clientRequestPath] = {events:0, ips:{}}; paths[e.clientRequestPath].events++; paths[e.clientRequestPath].ips[k] = 1;
    if (!ruleIds[rk]) { ruleIds[rk] = grp(); ruleIds[rk].source = e.source; } add(ruleIds[rk], e);
    const ck = 'AS' + e.clientAsn + ' ' + e.clientASNDescription + ' | ' + e.source + ' | ' + rk;
    if (!clusters[ck]) clusters[ck] = grp(); add(clusters[ck], e);
    const ak = 'AS' + e.clientAsn + ' ' + e.clientASNDescription; if (!asnRules[ak]) asnRules[ak] = {rules:{}, clusters:{}}; asnRules[ak].rules[rk] = 1; asnRules[ak].clusters[ck] = 1;
    if (!asnGroups[ak]) asnGroups[ak] = grp(); add(asnGroups[ak], e);
    if (!countryIps[e.clientCountryName]) countryIps[e.clientCountryName] = {}; countryIps[e.clientCountryName][k] = 1;
  });
  const topN = 10, rowCap = 3, rankCap = 12, pathCap = 6, ipCap = 4, ruleCap = 3, restCap = 20;
  function evOf(ip) { return ips[ip] ? ips[ip].events : 0; }
  function capIps(l) { return l.slice().sort(function (a, b) { return evOf(b) - evOf(a); }).slice(0, ipCap); }
  function notListed(l) { return Math.max(0, l.length - ipCap); }
  function rows(o, full) { return Object.keys(o).map(function (k) { const g = o[k]; const ipl = Object.keys(g.ips); const row = {key:k, events:g.events, distinctIps:ipl.length, ips:capIps(ipl), ipsNotListed:notListed(ipl)}; if (g.source) { row.source = g.source; row.ruleName = ruleName[k] || null; } if (full) { const al = Object.keys(g.asns); row.distinctPaths = Object.keys(g.paths).length; row.distinctAsns = al.length; row.asns = al.slice(0, ipCap); row.asnsNotListed = notListed(al); row.actionCounts = g.actions; row.first = g.first; row.last = g.last; row.spanSeconds = secs(g.first, g.last); row.daysWithEvents = Object.keys(g.days).length; row.days = Object.keys(g.days).sort(); } return row; }).sort(function (a, b) { return b.events - a.events; }); }
  const byAsnRows = rows(asnGroups, true).map(function (row) { const a = asnRules[row.key] || {rules:{}, clusters:{}}; row.distinctRules = Object.keys(a.rules).length; row.distinctClusters = Object.keys(a.clusters).length; return row; });
  const byRuleRows = rows(ruleIds, true);
  const pathRows = rows(paths, false).map(function (row) { row.key = safe(row.key); return row; });
  let list = Object.values(ips).map(function (x) { const pk = Object.keys(x.paths).sort(function (a, b) { return x.paths[b] - x.paths[a]; }); const rl = Object.keys(x.rules).map(function (k) { return ruleName[k] ? k + ' = ' + ruleName[k] : k; }); return {ip:x.ip, version: x.ip.indexOf(':') >= 0 ? 'IPv6' : 'IPv4', events:x.events, country:x.country, asn:x.asn, asnName:x.asnName, actions:Object.keys(x.actions), actionCounts:x.actions, sources:Object.keys(x.sources), sourceCounts:x.sources, distinctRules: rl.length, rules: rl.slice(0, ruleCap), rulesNotListed: Math.max(0, rl.length - ruleCap), distinctPaths: pk.length, topPaths: pk.slice(0, 4).map(function (p) { return safe(p); }), agents:Object.keys(x.agents).slice(0, 1).map(function (a) { return safe(a, 40); }), first:x.first, last:x.last, spanSeconds:secs(x.first, x.last), daysWithEvents:Object.keys(x.days).length, days:Object.keys(x.days).sort(), dayGapsDays: gaps(Object.keys(x.days).sort()), everyNDays: everyN(Object.keys(x.days).sort()), sameTimeOfDayAcrossDays: Object.keys(x.days).length >= 3 && (x.minuteMax - x.minuteMin) <= 10, timeOfDayRangeUTC: (Object.keys(x.days).length >= 3 && (x.minuteMax - x.minuteMin) <= 10) ? hhmm(x.minuteMin) + (x.minuteMax > x.minuteMin ? '-' + hhmm(x.minuteMax) : '') : null, pathSetKey: Object.keys(x.paths).sort().join('\n')}; }).sort(function (a, b) { return b.events - a.events; });
  list.forEach(function (x) { x.eventsRank = 1 + list.filter(function (y) { return y.events > x.events; }).length; });
  const setGroups = {}; list.forEach(function (x) { (setGroups[x.pathSetKey] = setGroups[x.pathSetKey] || []).push(x.ip); });
  const pathSetAll = Object.keys(setGroups).filter(function (k) { return setGroups[k].length > 1; }).map(function (k) { return {ipCount: setGroups[k].length, ips: capIps(setGroups[k]), ipsNotListed: notListed(setGroups[k]), distinctPaths: k.split('\n').length}; }).sort(function (a, b) { return b.ipCount - a.ipCount; });
  list = list.map(function (x) { const c = Object.assign({}, x); delete c.pathSetKey; const same = (setGroups[x.pathSetKey] || []).filter(function (ip) { return ip !== x.ip; }); c.identicalPathSetIps = capIps(same); c.identicalPathSetIpsNotListed = notListed(same); return c; });
  const maxEv = list.length ? list[0].events : 0; const minEv = list.length ? list[list.length - 1].events : 0;
  function extreme(v) { const l = list.filter(function (x) { return x.events === v; }).map(function (x) { return x.ip; }); return {events: v, ipCount: l.length, ips: capIps(l), ipsNotListed: notListed(l)}; }
  const extremes = {mostEvents: extreme(maxEv), fewestEvents: extreme(minEv)};
  function prefixGroups(bits) { const g = {}; list.forEach(function (x) { if (x.version !== 'IPv4') return; const p = x.ip.split('.').slice(0, bits / 8).join('.') + '.0.0.0'.slice(0, (4 - bits / 8) * 2) + '/' + bits; (g[p] = g[p] || []).push(x.ip); }); return Object.keys(g).map(function (p) { return {prefix: p, ipCount: g[p].length, ips: capIps(g[p]), ipsNotListed: notListed(g[p])}; }).sort(function (a, b) { return b.ipCount - a.ipCount; }); }
  const p16 = prefixGroups(16), p24 = prefixGroups(24);
  const s16 = p16.filter(function (p) { return p.ipCount > 1; }), s24 = p24.filter(function (p) { return p.ipCount > 1; });
  const ipv4Prefixes = {by16: p16.slice(0, rowCap), by16NotShown: Math.max(0, p16.length - rowCap), by24: p24.slice(0, rowCap), by24NotShown: Math.max(0, p24.length - rowCap)};
  const sharedPrefixes = {by16: s16.slice(0, rowCap), by16NotShown: Math.max(0, s16.length - rowCap), by24: s24.slice(0, rowCap), by24NotShown: Math.max(0, s24.length - rowCap)};
  const rankAll = Object.values(list.reduce(function (g, x) {
    (g[x.eventsRank] = g[x.eventsRank] || {eventsRank: x.eventsRank, events: x.events, ips: []}).ips.push(x.ip); return g; }, {}))
    .sort(function (a, b) { return a.eventsRank - b.eventsRank; })
    .map(function (r) { return {eventsRank: r.eventsRank, events: r.events, ipCount: r.ips.length, ips: capIps(r.ips), ipsNotListed: notListed(r.ips)}; });
  const eventsRankGroups = rankAll.length > rankCap ? rankAll.slice(0, rankCap - 1).concat([rankAll[rankAll.length - 1]]) : rankAll;
  const priorContainment = PRIOR.map(function (ip) { const x = list.filter(function (y) { return y.ip === ip; })[0]; return {ip: ip, seenThisPeriod: !!x, eventsThisPeriod: x ? x.events : 0, blockedBy: x ? x.rules : [], blockedByNotListed: x ? x.rulesNotListed : 0}; });
  const notListedAll = list.filter(function (x) { return PRIOR.indexOf(x.ip) < 0; });
  const listedSeen = priorContainment.filter(function (x) { return x.seenThisPeriod; });
  const listedNotSeen = priorContainment.filter(function (x) { return !x.seenThisPeriod; });
  const clusterRows = rows(clusters, true);
  const topCluster = clusterRows[0] || null;
  const priorContainmentSummary = {listedIps: PRIOR.length, listedSeenThisPeriod: listedSeen.length, listedSeenIps: listedSeen.map(function (x) { return x.ip; }), listedNotSeenThisPeriod: listedNotSeen.length, listedNotSeenIps: listedNotSeen.map(function (x) { return x.ip; }), eventsFromListedIps: listedSeen.reduce(function (a, x) { return a + x.eventsThisPeriod; }, 0), notListedIps: notListedAll.length, notListedIpList: notListedAll.slice(0, ipCap).map(function (x) { return x.ip; }), notListedIpListNotShown: notListed(notListedAll), eventsFromNotListedIps: notListedAll.reduce(function (a, x) { return a + x.events; }, 0)};
  const topClusterSummary = topCluster ? {key: topCluster.key, events: topCluster.events, eventsOutsideTopCluster: ev.length - topCluster.events, ipsOutsideTopCluster: list.length - topCluster.distinctIps} : null;
  const dayKeys = Object.keys(byDay).sort();
  const byCountryIpsAll = Object.keys(countryIps).map(function (c) { const l = Object.keys(countryIps[c]); return {country: c, distinctIps: l.length, ips: capIps(l), ipsNotListed: notListed(l)}; }).sort(function (a, b) { return b.distinctIps - a.distinctIps; });
  const countryKeys = Object.keys(byCountry).sort(function (a, b) { return byCountry[b] - byCountry[a]; });
  const byCountryTop = {}; countryKeys.slice(0, rowCap).forEach(function (c) { byCountryTop[c] = byCountry[c]; });
  const priorSeen = list.filter(function (x) { return PRIOR.indexOf(x.ip) >= 0; }).slice(0, topN);
  const top = priorSeen.concat(list.filter(function (x) { return PRIOR.indexOf(x.ip) < 0; }).slice(0, topN - priorSeen.length));
  const rest = list.filter(function (x) { return top.indexOf(x) < 0; });
  return JSON.stringify({
    priorContainment: priorContainment,
    priorContainmentSummary: priorContainmentSummary,
    topClusterSummary: topClusterSummary,
    zone: {name: zone.name, plan: zone.plan && zone.plan.name},
    period: {since: since, until: until, firstEvent: ev.length ? ev[0].datetime : null, lastEvent: ev.length ? ev[ev.length - 1].datetime : null, eventSpanSeconds: ev.length ? secs(ev[0].datetime, ev[ev.length - 1].datetime) : 0, utcDatesWithEvents: dayKeys.length, windowSeconds: secs(since, until)},
    totals: {events: ev.length, capped: ev.length >= 1000, distinctIps: list.length, ipv4Ips: list.filter(function (x) { return x.version === 'IPv4'; }).length, ipv6Ips: list.filter(function (x) { return x.version === 'IPv6'; }).length, distinctRules: Object.keys(ruleIds).length, distinctPaths: pathRows.length, distinctAsns: byAsnRows.length, distinctCountries: byCountryIpsAll.length},
    byAction: byAction, bySource: bySource, byCountry: byCountryTop, byCountryNotShown: Math.max(0, countryKeys.length - rowCap), byCountryIps: byCountryIpsAll.slice(0, rowCap), byCountryIpsNotShown: Math.max(0, byCountryIpsAll.length - rowCap), byDay: byDay,
    byAsn: byAsnRows.slice(0, rowCap), byAsnNotShown: Math.max(0, byAsnRows.length - rowCap),
    byRule: byRuleRows.slice(0, rowCap), byRuleNotShown: Math.max(0, byRuleRows.length - rowCap),
    clusters: clusterRows.slice(0, rowCap), clustersNotShown: Math.max(0, clusterRows.length - rowCap),
    extremes: extremes,
    eventsRankGroups: eventsRankGroups, eventsRankGroupsNotShown: Math.max(0, rankAll.length - rankCap),
    sharedPrefixes: sharedPrefixes,
    ipv4Prefixes: ipv4Prefixes,
    pathSetGroups: pathSetAll.slice(0, rowCap), pathSetGroupsNotShown: Math.max(0, pathSetAll.length - rowCap),
    topPaths: {shown: pathRows.slice(0, pathCap), notShown: Math.max(0, pathRows.length - pathCap)},
    customRulesError: rulesError,
    enrichIpList: top.map(function (x) { return x.ip; }),
    enrichIpv4List: top.filter(function (x) { return x.version === 'IPv4'; }).map(function (x) { return x.ip; }),
    ips: top,
    ipsNotShown: {count: rest.length, events: rest.reduce(function (a, x) { return a + x.events; }, 0), rows: rest.slice(0, restCap).map(function (x) { return {ip: x.ip, events: x.events, eventsRank: x.eventsRank, country: x.country, asn: x.asn, asnName: x.asnName, sources: x.sources}; }), rowsNotShown: Math.max(0, rest.length - restCap)}
  });
}
```

2. ENRICHMENT — call greynoise-service tool budget first. Then: greynoise-service check_ips ONCE with enrichIpv4List (IPv4 only — IPv6 is out of its scope; say so); abuseipdb-service bulk_check ONCE with enrichIpList (it never holds more than 10 IPs); internetdb-service lookup_ips ONCE with enrichIpList. Send no IP from ipsNotShown to any service: those IPs are outside the 10 enriched IPs and are not enriched, by design. If the GreyNoise budget is short, check ONE IP per cluster (from the returned clusters; an IP that no shown cluster row names counts as a cluster of its own). Never retry an IP that came back checked:false. Quote every enrichment value as returned, with fetchedAt and fromCache where given; the platform keeps each service's result and the budget reading as source data.

ENRICHMENT COVERAGE (mandatory): the platform writes the coverage table from the recorded calls: one row per IP in enrichIpList, one column per service (GreyNoise, AbuseIPDB, InternetDB), each cell `returned`, `not returned (<the service's reason>)` or `not sent`. No role writes or copies it. IPs in ipsNotShown have no row: they were sent to no service by design, and the report says so in their own section, not per service. Every statement anywhere in the report about which IPs a source checked — the summary and the email summary included — names the IPs or points to the coverage table. Never write "all", "every" or a number of IPs checked, except a number the platform's coverage line for that service states, quoted in its own words (NUMBERS RULE): a coverage count a role forms is counting by hand.

3. ENRICHMENT AGGREGATES — after the step-2 calls (they answer from each service's cache, so they spend no budget), the Acquirer makes these FIVE calls, each with the aggregate spec sent exactly as written, using exactly the IP list sent in step 2 (enrichIpList never holds more than 10 IPs, so each AbuseIPDB call takes it whole). Every aggregate counts only the IPs in enrichIpList (enrichIpv4List for GreyNoise), never all IPs: say so wherever an aggregate is quoted. The hub counts over the service's complete answer and returns only the counts (`rows`, `totals`, `rest`), never the records; quote them, never add rows up. If a call is refused or fails for any reason, do not retry it, continue with the other calls, the platform shows the error text under that label in the source data, and have the Writer state 'not computed' for every count and ranking over that service; the per-IP values from step 2 remain quotable (each IP's own value, never a tally).
- A-GN-OBSERVED: services(action:'call', targetService:'greynoise-service', tool:'check_ips', arguments:{ ips: <enrichIpv4List> }, aggregate:{ from:'results', groupBy:['observed'], metrics:{ ips:'countDistinct:ip', which:'values:ip' } })
- A-GN-CLASS: services(action:'call', targetService:'greynoise-service', tool:'check_ips', arguments:{ ips: <enrichIpv4List> }, aggregate:{ from:'results', groupBy:['classification'], metrics:{ ips:'countDistinct:ip', which:'values:ip' } })
- A-IDB-RECORDED: services(action:'call', targetService:'internetdb-service', tool:'lookup_ips', arguments:{ ips: <enrichIpList> }, aggregate:{ from:'results', groupBy:['recorded'], metrics:{ ips:'countDistinct:ip', which:'values:ip' } })
- A-ABUSE-RANK: services(action:'call', targetService:'abuseipdb-service', tool:'bulk_check', arguments:{ ips: <enrichIpList> }, aggregate:{ from:'results', groupBy:['ip'], metrics:{ reports:'max:result.totalReports' }, sort:{ by:'reports', dir:'desc' }, limit:10 })
- A-ABUSE-SCORE: services(action:'call', targetService:'abuseipdb-service', tool:'bulk_check', arguments:{ ips: <enrichIpList> }, aggregate:{ from:'results', groupBy:['result.abuseConfidenceScore'], metrics:{ ips:'countDistinct:ip', which:'values:ip' }, sort:{ by:'abuseConfidenceScore', dir:'desc' } })
The platform shows each result in the source data under its label (A-GN-OBSERVED …) only when the call sent exactly the spec written above; a call sent with any other spec is shown without a label, and every count and ranking it would give is "not computed". Quote a group's own row: "A-GN-OBSERVED: observed true — <rows[i].ips> IPs (<rows[i].which.values>)". Never add, subtract or combine rows; a count that no single row states is "not computed". Ties in A-ABUSE-RANK are shown as equal `reports` values: name every tied IP. GreyNoise covers IPv4 only, so A-GN-OBSERVED and A-GN-CLASS count the IPv4 IPs sent (enrichIpv4List), not the IPv6 IPs — say so.
Reading an aggregate: a row's own metric (ips, reports, which.values) states that group; totals.inputItems is the number of IPs sent and totals.matchedItems the number the spec matched — never call either 'checked'; use them as M in 'N of M'. A group whose field is missing (null) means that service returned no value for those IPs: say 'no value returned' and cite the coverage table, never 'unknown', 'benign' or 'safe'. If which.shown is less than which.distinct, name only the shown IPs and say the list is truncated. Quote rest only as returned; never claim a tie or ranking past the limit. 'None' is written only as 'A-X returned no row for <group>'; if rows is empty, write 'A-X returned no rows'. siblings is the service's own message: quote it, never interpret it.

DOMAIN NOTES (read before interpreting; these notes are given facts for every role: a report may state them, with no returned field, and a reviewer does not count them as unsupported):
- Budget wording: an enrichment result with fromCache: true spent no budget. Never write that a budget or quota was exhausted, spent or used up unless that service's budget reading returns remaining 0; quote the budget reading (used, remaining) as returned.
- source values: "firewallCustom" = a custom WAF rule written by the zone's owner; quote its ruleName as returned. "firewallManaged" = a rule of the Cloudflare Managed Free Ruleset (a managed WAF ruleset on the Free plan); its ruleId names the rule and its rule name is not returned — say so, do not guess. "bic" = Browser Integrity Check (blocks clients with missing or abusive headers, typically scripts). Any other value: quote it and say its meaning was not looked up.
- priorContainment comes from the code, not from you: an IP with seenThisPeriod true and a blockedBy entry naming a custom rule was blocked by that rule this week. State that as a fact only from those returned fields. "seenThisPeriod: false" means the IP made no blocked request in the window — not that it is safe.
- days and daysWithEvents (and period.utcDatesWithEvents) count UTC calendar dates; the window is windowSeconds long and touches up to 8 UTC dates, the first and last partial — quote 'daysWithEvents N' and never 'N of 7 days' or 'the full window'. A spanSeconds is first-to-last event, not time spent active: never write 'active for' or 'lasted'. A spanSeconds of 0 for a one-event IP says nothing.
- If totals.capped is true, the events returned are the OLDEST 1,000 in the window (period.lastEvent is where they stop): say that every events, span, days and rank figure covers only that part of the window, and do not use the next note.
- GreyNoise observed and classification are the service's own labels: quote them as returned. For AbuseIPDB, use abuseConfidenceScore, totalReports, lastReportedAt, usageType and isp. observed:false and classification 'unknown' are not evidence that an IP is safe.
- GreyNoise checks IPv4 addresses only: an IPv6 address is never sent to it, so the coverage table shows `not sent` under GreyNoise for every IPv6 IP. A report may say so for such an IP, for example "not checked by GreyNoise: IPv6 — the service covers IPv4 only". Why an IP was not sent to a service is stated only as its coverage cell plus that service's budget reading (`used`, `remaining`) as returned, or this IPv6 note; which IP a role chose to stand for a cluster is never stated as a reason.
- Every event in the window was blocked (see byAction); none reached the site. Never write that an IP "attacked successfully", "breached" or "accessed" anything.
- Never put request paths into any service argument; report paths only from the returned data.
- Scope of the detail: only the 10 IPs in `ips` (enrichIpList) are enriched and given a suggested disposition. They are the prior-containment IPs seen this period (in events order; at most 10 of them), then the IPs with the most events, 10 in all — so `ips` is not the 10 busiest IPs whenever a prior-containment IP is seen: never call it "the top 10" or "the busiest IPs", and state an IP's standing only by quoting its eventsRank. Every other IP appears in `ipsNotShown` and is written "not enriched — outside the 10 enriched IPs". Name those IPs from ipsNotShown.rows; where ipsNotShown.rowsNotShown is more than 0, quote it with its field name as the IPs not named. Every total in `totals` and every eventsRank is over ALL IPs. A list that a `…NotShown` or `…NotListed` field says is cut is never described as complete: quote that field beside the list. ipsNotShown.events is a returned field: quote it, never add the rows up.

PLATFORM-WRITTEN SECTIONS (applies to every role): the platform works out the suggested disposition of each IP in enrichIpList — the first matching rule of the DISPOSITION SPEC in this pipeline's brief (read only by the platform; its rules are printed in the platform's own section), from the services' recorded results — and writes three sections of the report itself: "Suggested disposition per IP", "Containment candidates" and "Email-ready summary"; it also writes the report's last section, "Source totals (as returned)": the source data and the coverage table, as recorded. No role works out, lists or counts dispositions, and the Writer does not write those four sections (the platform places the first three before "Source totals"). Where another section mentions an IP's suggestion, it names the rule id only (for example "R1"). Never state that an IP is malicious, targeted or safe as a fact; only quote what each source says. A Reviewer does not expect those four sections in the draft.

DISPOSITION SPEC (the platform computes each IP's rule from this; first match wins, in the order listed; R1-blocked = R1 for an IP a custom rule blocked this period, no new action):
```json
{
 "version": 1,
 "subjects": {
  "service": "cloudflare-service",
  "tool": "execute",
  "from": "enrichIpList"
 },
 "sources": {
  "cf": {
   "service": "cloudflare-service",
   "tool": "execute",
   "from": "ips",
   "key": "ip"
  },
  "gn": {
   "service": "greynoise-service",
   "tool": "check_ips",
   "from": "results",
   "key": "ip",
   "notCheckedWhen": {
    "field": "checked",
    "equals": false
   }
  },
  "abuse": {
   "service": "abuseipdb-service",
   "tool": "bulk_check",
   "from": "results",
   "key": "ip",
   "value": "result",
   "okField": "ok"
  }
 },
 "rules": [
  {
   "id": "R1-blocked",
   "suggest": "no new action",
   "when": {
    "all": [
     {
      "field": "gn.classification",
      "op": "eq",
      "value": "malicious"
     },
     {
      "field": "abuse.abuseConfidenceScore",
      "op": "gte",
      "value": 75
     },
     {
      "field": "cf.sources",
      "op": "contains",
      "value": "firewallCustom"
     }
    ]
   }
  },
  {
   "id": "R1",
   "suggest": "contain",
   "when": {
    "all": [
     {
      "field": "gn.classification",
      "op": "eq",
      "value": "malicious"
     },
     {
      "field": "abuse.abuseConfidenceScore",
      "op": "gte",
      "value": 75
     }
    ]
   }
  },
  {
   "id": "R3",
   "suggest": "noise",
   "when": {
    "any": [
     {
      "field": "gn.riot",
      "op": "eq",
      "value": true
     },
     {
      "field": "gn.classification",
      "op": "eq",
      "value": "benign"
     }
    ]
   }
  },
  {
   "id": "R2",
   "suggest": "investigate",
   "when": {
    "all": [
     {
      "field": "abuse.abuseConfidenceScore",
      "op": "gte",
      "value": 75
     },
     {
      "any": [
       {
        "field": "gn.observed",
        "op": "eq",
        "value": false
       },
       {
        "coverage": "gn",
        "is": "not-checked"
       },
       {
        "coverage": "gn",
        "is": "not-returned"
       }
      ]
     }
    ]
   }
  },
  {
   "id": "R4",
   "suggest": "noise",
   "when": {
    "all": [
     {
      "field": "gn.noise",
      "op": "eq",
      "value": true
     },
     {
      "field": "abuse.abuseConfidenceScore",
      "op": "lt",
      "value": 25
     }
    ]
   }
  },
  {
   "id": "R5",
   "suggest": "investigate",
   "when": {
    "all": [
     {
      "field": "abuse.totalReports",
      "op": "eq",
      "value": 0
     },
     {
      "any": [
       {
        "field": "gn.observed",
        "op": "eq",
        "value": false
       },
       {
        "coverage": "gn",
        "is": "not-checked"
       },
       {
        "coverage": "gn",
        "is": "not-returned"
       }
      ]
     }
    ]
   }
  },
  {
   "id": "R7",
   "suggest": "investigate",
   "default": true
  }
 ],
 "containRules": [
  "R1"
 ],
 "blockedRules": [
  "R1-blocked"
 ]
}
```

DELIVERABLE (markdown, incident-triage shape):
- Summary: one paragraph restating period, totals, byAction and bySource as returned.
- Prior containment: one row per priorContainment entry, quoted, and the priorContainmentSummary values quoted for any statement about the IPs not on the list.
- Clusters: one row per returned cluster (key, events, distinctIps, ips, ipsNotListed, distinctPaths, distinctAsns, spanSeconds, daysWithEvents, days), quoted, and clustersNotShown quoted.
- Per-IP findings: one per IP in the returned ips order (the 10 enriched IPs) — the Cloudflare facts quoted, then GreyNoise, AbuseIPDB and InternetDB each on its OWN labelled line, quoted as returned (list InternetDB ports and vulns; never count them); say plainly when a source did not answer and why: quote the coverage table's cell for that IP and service, and, for an IP not sent to GreyNoise, quote either that service's budget reading (`used`, `remaining`) as returned or, for an IPv6 IP, the GreyNoise DOMAIN NOTE — never a reason a role chose (such as "same cluster as …").
- IPs not enriched: one line per ipsNotShown row, in its order — ip, events, eventsRank, country, asn, asnName, sources, quoted — each written "not enriched — outside the 10 enriched IPs"; then ipsNotShown.count and ipsNotShown.events quoted with their field names, and, where ipsNotShown.rowsNotShown is more than 0, that field quoted as the IPs not named here.
- Correlations stated as facts, using only the returned clusters, byAsn, byRule, extremes, eventsRankGroups, sharedPrefixes, ipv4Prefixes, pathSetGroups, identicalPathSetIps, listedNotSeenIps and the row fields spanSeconds, days, daysWithEvents and distinctAsns — and, for enrichment, only the step-3 aggregates (A-GN-OBSERVED, A-GN-CLASS, A-IDB-RECORDED, A-ABUSE-RANK, A-ABUSE-SCORE), quoted with their labels. A tie in events is written only as the quote of its row, for example: "`eventsRankGroups` row eventsRank 2: events 3, ipCount 3, ips [the row's IPs, each named]". State the extremes only by quoting the first and the last `eventsRankGroups` rows, each whole, as '`eventsRankGroups` row eventsRank <eventsRank>: events <events>, ipCount <ipCount>, ips [<ips>]'; never say in your own words whether an extreme is tied ('tied', 'not tied', 'neither extreme', 'no tie', 'held by one IP') — the ipCount you quote says it. Shared prefixes are written only as the quote of `sharedPrefixes`, for example: "`sharedPrefixes.by16` [] and `sharedPrefixes.by24` [] — no shared /16 or /24 prefix"; never 'adjacent', 'neighbouring' or 'same range'. Timing fields (days, dayGapsDays, everyNDays, timeOfDayRangeUTC) describe ONE IP each: never compare the timing of two IPs.
- Not written by the Writer: "Suggested disposition per IP", "Containment candidates", "Email-ready summary" and "Source totals (as returned)" — the platform writes and places them (PLATFORM-WRITTEN SECTIONS). The draft ends with its own last section.
- The reviewer checks every number, every correlation and every characterising word in the draft against the source data the platform shows it; a number, correlation or characterisation the source data does not support is an error.
Never invent events, IPs or values; say plainly what could not be read. The Cloudflare token is read-only: any block is a human action after approval, never part of this run.
