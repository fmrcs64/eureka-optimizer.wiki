<html>
<body>
<!--StartFragment--><html><head></head><body><h1>eureka-optimizer Wiki</h1>
<h2>Overview</h2>
<p><strong>eureka-optimizer</strong> is a machine learning-driven compiler optimization tool that analyzes LLVM IR and suggests LLVM transformation passes to improve code performance. It supports any language that compiles to LLVM IR — C, C++, Rust, and others — and is invoked via CLI.</p>
<p>The core idea: instead of relying on fixed heuristics like <code>-O2</code> or <code>-O3</code>, eureka-optimizer learns from IR features to predict which transformations will yield the best results for a given program.</p>
<hr>
<h2>Architecture</h2>
<pre><code>Source Code (.c, .rs, ...)
        │
        ▼
   clang/rustc --emit=llvm-ir
        │
        ▼
  loader.rs  ←─────────────── loads .ll / .bc via inkwell
        │
        ▼
  extract_features.rs  ←────── builds IRGraph from Module
        │   ├─ Node::Function
        │   ├─ Node::BasicBlock
        │   └─ Node::Instruction  ←── cost via TTI (ffi.rs + tti_wrapper.cpp)
        ▼
  schema.rs  ←─────────────── serializes features to JSON (W.I.P)
        │
        ▼
  XGBoost / GNN (Python)  ←── predicts best LLVM passes (W.I.P)
        │
        ▼
  opt  ←───────────────────── applies suggested transformations
</code></pre>
<hr>
<h2>Modules</h2>
<h3><code>loader.rs</code></h3>
<p>Loads a <code>.ll</code> (LLVM IR text) or <code>.bc</code> (LLVM bitcode) file using inkwell and returns a <code>Module</code>. This is the entry point for IR analysis.</p>
<pre><code>loader::load_module("program.ll", &amp;context) → Module
</code></pre>
<h3><code>extract_features.rs</code></h3>
<p>Core of the feature extraction pipeline. Defines the IR graph representation and extracts numerical features from each node type.</p>
<p><strong>Structs:</strong></p>
<ul>
<li><code>IRGraph</code> — the full graph with nodes, edges, and metadata</li>
<li><code>Node</code> — enum with three variants:
<ul>
<li><code>Function</code> — argument count</li>
<li><code>BasicBlock</code> — predecessor/successor counts, is_entry, is_exit</li>
<li><code>Instruction</code> — opcode index, operand count, TTI latency cost</li>
</ul>
</li>
<li><code>Edge</code> — directed edge between nodes with kind (Function→BB, BB→BB CFG, BB→Instruction)</li>
<li><code>FeatureVector</code> — <code>Vec&lt;f32&gt;</code> output per node</li>
</ul>
<p><strong>Feature layout per node type:</strong></p>

Node | Feature vector
-- | --
Function | [arg_count]
BasicBlock | [pred_count, succ_count, is_entry, is_exit]
Instruction | [cost, opcode_id, operand_count]


<hr>
<h2>CLI Usage</h2>
<pre><code class="language-bash"># Extract features from an LLVM IR file
cargo run -- --load-ir path/to/program.ll
</code></pre>
<p>To generate <code>.ll</code> from C:</p>
<pre><code class="language-bash">clang -O0 -emit-llvm -S program.c -o program.ll
</code></pre>
<p>To generate <code>.ll</code> from Rust:</p>
<pre><code class="language-bash">rustc --emit=llvm-ir program.rs
</code></pre>
<hr>
<h2>Building</h2>
<p>Requirements:</p>
<ul>
<li>Rust (stable)</li>
<li>LLVM 18.1.1 built from source with headers (<code>llvm-config</code> in PATH)</li>
<li>Clang++ 18 (for compiling <code>tti_wrapper.cpp</code>)</li>
<li>Windows SDK (if on Windows) or <code>libstdc++</code> (Linux/macOS)</li>
</ul>
<pre><code class="language-bash">cargo build
cargo run -- --load-ir program.ll
</code></pre>
<hr>
<h2>Roadmap</h2>
<h3>Done</h3>
<ul>
<li>IR loading via inkwell (<code>loader.rs</code>)</li>
<li>IRGraph construction from real LLVM Module</li>
<li>Feature extraction for Function, BasicBlock, Instruction nodes</li>
<li>CFG edges (predecessor/successor blocks) via <code>llvm-sys</code></li>
<li>Real instruction latency cost via LLVM TTI C++ FFI</li>
<li>CLI interface</li>
</ul>
<h3>In Progress</h3>
<ul>
<li><code>schema.rs</code> — JSON serialization of feature vectors for ML pipeline</li>
<li>Fix anonymous BasicBlock/Function names in debug output</li>
</ul>
<h3>Planned</h3>
<ul>
<li><strong>XGBoost pipeline</strong> — train a model on <code>-O0</code> vs <code>-O2</code> IR feature pairs to predict optimization opportunity</li>
<li><strong>GNN support</strong> — use the IRGraph structure directly as input to a Graph Neural Network</li>
<li><strong>SQLite reporting</strong> — weekly model performance reports</li>
<li><strong>Multi-architecture support</strong> — extend TTI wrapper beyond x86_64 (AArch64, RISC-V)</li>
<li><strong>Pass prediction</strong> — predict specific LLVM passes (<code>mem2reg</code>, <code>instcombine</code>, <code>loop-unroll</code>, etc.) instead of just optimization level</li>
<li><strong>Benchmark suite</strong> — automated <code>.ll</code> generation from C benchmark programs for training data</li>
</ul>
<hr>
<h2>Design Decisions</h2>
<p><strong>Why Rust for feature extraction?</strong>
Performance and safety when traversing large IR graphs. The inkwell bindings provide a safe API over the LLVM C API without sacrificing speed.</p>
<p><strong>Why C++ for TTI?</strong>
The LLVM <code>TargetTransformInfo</code> API is C++ only — it is not exposed via the LLVM C API. A thin <code>extern "C"</code> wrapper is the only way to access real instruction costs from Rust.</p>
<p><strong>Why XGBoost before GNN?</strong>
XGBoost works on flat feature vectors and is easier to train and interpret. The IRGraph structure is already in place for GNN when the time comes — the transition will be incremental.</p>
<p><strong>Why per-instruction cost instead of per-function?</strong>
Function-level cost aggregates information that is already available via static analysis. Per-instruction cost gives the model finer-grained signal about where optimization opportunities exist.</p></body></html><!--EndFragment-->
</body>
</html>