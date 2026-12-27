### Hi, I'm Yangguang Sun (孙阳光)

I am a Master's student in Control Engineering at **Northeastern University (NEU)** (2025–2028), previously a research intern at the Embodied Brain Lab, **Tianjin University**.

My work sits at the intersection of **AI Systems** and **Embodied Robotics**—spanning low-latency LLM/MoE serving, multi-GPU infrastructure & hardware troubleshooting, and real-robot end-cloud deployment.

#### Research & Engineering Highlights
- **LLM/MoE Inference & Serving Systems**: Investigating inference optimization, decoding determinism, and high-concurrency serving stability for sparse MoE and hybrid-architecture LLMs (`vLLM`).
- **QwenDive — Full-Duplex Edge-Cloud Desktop Agent**: Low-latency MoE serving (`vLLM`, `Qwen4-35B-A3B-FP8`, `TP=2`, Prefix Cache, FP8 KV, `XGrammar`, 42.5 ms TTFT / 492 tok/s), edge ONNX audio offloading, low-bitrate H.264 streaming, and native C++ COM UIA automation.
- **Multi-GPU & Virtualization Infrastructure**: Built and maintained `8×RTX 4090` / `4×4090+2×A30` servers, deployed PVE virtualization for 1-to-32 concurrent VLA inference, and performed board/bus-level GPU diagnostics (`Xid`/UUID isolation, A30 I2C/SPI debugging).
- **Embodied AI & Robotics**:
  - **LoopROS** (*CVPR 2027 Under Review*, `arXiv:2612.16642`, Co-author): Real-robot platform integration and deployment for embodied recursive self-improvement.
  - **Dual-Arm End-Cloud VLA System** (*National 1st Prize, 21st China Graduate Electronics Design Contest*, Team Captain): ZeroMQ end-cloud loop, C/C++ kinematics, ROCm-to-CUDA migration, and MuJoCo/Isaac Sim validation.
  - **25-DoF Humanoid Whole-Body RL (`ooloBot O1`)**: 147M-step GPU parallel training (`MuJoCo Warp`), torque-limited retraining, and sub-millisecond (`0.925 ms`) CPU ONNX policy inference.

#### Tech Stack
`C/C++` · `Python` · `PyTorch` · `vLLM` · `ONNX Runtime` · `CUDA / ROCm` · `Proxmox VE` · `ROS 2` · `MuJoCo / Isaac Sim` · `Embedded Systems & PCB`

#### Looking For
Research internships and **2028 PhD opportunities** in **AI Systems / AI Infra** or **Embodied AI Systems**.  
📫 Contact: `yangguang.sun@outlook.com`