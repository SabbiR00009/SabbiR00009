![Md Sabbir Hossain · Multimodal AI and full-stack development · Dhaka, Bangladesh](./assets/sabbir.svg)

I study Computer Science and Engineering at **East West University**, with a focus on data science. I’m especially interested in how people can check an AI answer against the document it came from.

[Email me](mailto:sabbir.hossain.28678@gmail.com) · [Hugging Face](https://huggingface.co/sabbir00009) · [All repositories](https://github.com/SabbiR00009?tab=repositories)

## TinyVLM-BD · Bangla–English document AI

**“মোট বিল কত?”** *What’s the total on the bill?* Ask about a photo or PDF and the Android app looks for the line that supports its answer. If the evidence is weak, it asks you to double-check.

Our four-person capstone team assembled **30,399 records from nine sources** and fine-tuned **Gemma 3n E4B** with 4-bit QLoRA on one NVIDIA T4. On 475 CORD receipt questions, the model scored **0.944 out of 1** for answer similarity (ANLS).

**[Read the case study](./work/tinyvlm-bd.md)** · [Training notebooks](https://github.com/SabbiR00009/Capstone/tree/main/Notebooks) · [Android app](https://github.com/SabbiR00009/Capstone/tree/main/App/TinyVLMBD) · [Model weights](https://huggingface.co/sabbir00009/tinyvlm-bd-gguf)

## Selected projects

### [AgriCrossGraph](https://github.com/SabbiR00009/agricrossgraph/tree/main/agricrossgraph) · Computer vision

I’m exploring whether a leaf disease classifier can recognize symptoms on a new crop. The [ResNet-50 experiment](https://github.com/SabbiR00009/agricrossgraph/blob/6e2b29b8af778156658e2b7ec8c348d86701c27d/agricrossgraph/configs/experiments/baseline_cnn_loco.yaml) trains on three crops and tests on the fourth.

`Python` `PyTorch` `timm`

### [Chinese Bazar](https://github.com/SabbiR00009/Chinese-Bazar) · E-commerce

A storefront and seller dashboard for Bangladesh. I designed checkout to handle duplicate requests and prevent overselling when two customers try to buy the last item. [See how the order checks work](./work/checkout.md).

`TypeScript` `React` `Cloudflare Workers` `D1`

### [Bengal International University](https://github.com/SabbiR00009/Bengal-International-University) · Academic software

A portal for students, faculty and administrators. The [registration workflow](https://github.com/SabbiR00009/Bengal-International-University/blob/c5763892e3cf15780ba12fd0875604fc85de63ef/backend/controllers/student/advisingController.js#L116-L178) checks seat availability and timetable conflicts across a student’s entire course selection before saving it.

`React` `Express` `MySQL` `Docker`

---

For questions about my work or collaboration, reach me at **[sabbir.hossain.28678@gmail.com](mailto:sabbir.hossain.28678@gmail.com)**.
