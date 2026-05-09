When executing long-running nodes on a remote server, the process will be killed if the SSH session drops or the terminal is closed. Using `nohup` with output redirection keeps the job alive and captures logs for later analysis.

---

## Basic pattern

```bash
nohup kedro run --nodes <node_name> > logs/<node_name>_YYYYMMDD.log 2>&1 &
```

- `nohup` — prevents the process from receiving the hangup signal when the session ends  
- `> logs/...log` — redirects stdout to a dated log file  
- `2>&1` — merges stderr into the same file  
- `&` — sends the process to the background immediately  

The shell will print the process ID (PID) on launch — save it if you need to monitor or kill the job later.

---

## Examples

**Species detection node:**
```bash
nohup kedro run --nodes species_detection_node \
  > logs/node_sp_detection_20260509.log 2>&1 &
```

**Full pipeline run:**
```bash
nohup kedro run > logs/pipeline_20260509.log 2>&1 &
```

**Multiple nodes in sequence:**
```bash
nohup kedro run --nodes node_a,node_b,node_c \
  > logs/pipeline_abc_20260509.log 2>&1 &
```

---

## Monitoring progress

Follow the log in real time from another terminal:

```bash
tail -f logs/node_sp_detection_20260509.log
```

Check whether the process is still running:

```bash
ps aux | grep kedro
```

---

## Push alerts with ntfy

[ntfy](https://ntfy.sh) is a simple HTTP-based pub/sub notification service. You can append a `curl` call at the end of the command so a push notification fires when the node finishes (or fails).

**On success:**
```bash
nohup kedro run --nodes species_detection_node \
  > logs/node_sp_detection_20260509.log 2>&1 \
  && curl -s -d "species_detection_node finished ✓" ntfy.sh/pamflow-alerts \
  || curl -s -d "species_detection_node FAILED ✗" ntfy.sh/pamflow-alerts &
```

- `&&` sends the success message only if kedro exits with code 0  
- `||` sends the failure message otherwise  
- Replace `pamflow-alerts` with your private topic name  

**Subscribe on your phone:** install the ntfy app and subscribe to the same topic, or open `https://ntfy.sh/pamflow-alerts` in a browser.

> **Note:** ntfy topics are public by default. For sensitive project names, either self-host ntfy or use a long random string as the topic name (e.g. `pamflow-j7f3k9`).

---

## Recommended log naming convention

```logs/<node_name>_YYYYMMDD.log```

Example: `logs/node_sp_detection_20260509.log`

Consistent date-stamped names make it straightforward to associate logs with specific runs and track processing history over time.