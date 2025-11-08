chronoforge/
├─ Cargo.toml
└─ src/
└─ main.rs[package]
name = "chronoforge"
version = "0.1.0"
edition = "2021"


[dependencies]
tokio = { version = "1", features = ["full"] }
serde = { version = "1", features = ["derive"] }
anyhow = "1.0"use serde::{Deserialize, Serialize};
TaskDef { id: "B".into(), deps: vec!["A".into()], duration_ms: 200 },
TaskDef { id: "C".into(), deps: vec!["A".into()], duration_ms: 300 },
TaskDef { id: "D".into(), deps: vec!["B".into(), "C".into()], duration_ms: 150 },
];


// Build reverse index
let mut waiting: HashMap<String, TaskDef> = HashMap::new();
let mut dependents: HashMap<String, Vec<String>> = HashMap::new();
let mut remaining_deps: HashMap<String, usize> = HashMap::new();


for t in tasks.into_iter() {
remaining_deps.insert(t.id.clone(), t.deps.len());
for d in &t.deps {
dependents.entry(d.clone()).or_default().push(t.id.clone());
}
waiting.insert(t.id.clone(), t);
}


// ready queue
let mut ready: Vec<String> = waiting.iter().filter_map(|(k,v)| if v.deps.is_empty() { Some(k.clone()) } else { None }).collect();


// run loop
let mut handles = vec![];
let mut finished: HashSet<String> = HashSet::new();


while !ready.is_empty() {
let mut next_ready: Vec<String> = vec![];
for id in ready.drain(..) {
if let Some(task_def) = waiting.remove(&id) {
let dur = task_def.duration_ms;
// spawn
let h = task::spawn(async move {
run_task(&task_def.id, dur).await;
task_def.id
});
handles.push(h);
}
}


// wait a bit and collect finished
let (res, _, remaining) = futures::future::select_all(handles).await;
let finished_id = res?;
finished.insert(finished_id.clone());


// update dependents
if let Some(children) = dependents.get(&finished_id) {
for child in children {
if let Some(cnt) = remaining_deps.get_mut(child) {
*cnt = cnt.saturating_sub(1);
if *cnt == 0 {
next_ready.push(child.clone());
}
}
}
}


handles = remaining;
ready = next_ready;
}


// wait remaining handles
for h in handles {
let id = h.await?;
println!("finalized: {}", id);
}


println!("All tasks done (ChronoForge demo)");
Ok(())
}
