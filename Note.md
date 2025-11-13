🎯 Objective:

I have already installed Hyperledger Caliper on my Linux (Ubuntu) system.
Now I want to set up a complete performance benchmarking environment for my Hyperledger Fabric v2.5 network.
Please guide me step-by-step to configure and run the benchmark, and finally generate a Caliper HTML report/dashboard.

⚙️ Environment Info:

Caliper is already installed

Node.js version: v18

Hyperledger Fabric network is running (v2.5)

Workspace directory: /home/ubuntu/caliper-workspace

🧩 Tasks for you:

Create the full Caliper workspace folder structure:

caliper-workspace/
├─ benchmarks/
│  ├─ config.yaml
│  └─ workload/addAsset.js
├─ networks/
│  └─ fabric-network.yaml
└─ package.json


Write the file contents:

benchmarks/config.yaml: define a benchmark configuration with 2 rounds, each sending 50 TPS

benchmarks/workload/addAsset.js: create a simple workload module that invokes the Fabric chaincode function CreateAsset

networks/fabric-network.yaml: define a minimal Fabric network configuration (mychannel, basic contract, one organization)

Provide exact terminal commands to:

Bind Caliper to Fabric (npx caliper bind --caliper-bind-sut fabric:2.5)

Run the benchmark

View the generated HTML dashboard report

Explain the output report:
Describe what each metric means in the Caliper dashboard — e.g. TPS, latency (avg/min/max), success/failure ratio, resource usage graphs, etc.

Optional (Advanced):
Show how to enable real-time monitoring with Prometheus or Docker stats within Caliper’s monitor section.

⚡️ Goal:

By the end, I should have a working Caliper test setup so that I can simply run this command:

npx caliper launch manager \
  --caliper-workspace . \
  --caliper-benchconfig benchmarks/config.yaml \
  --caliper-networkconfig networks/fabric-network.yaml


and then open the generated dashboard at:

report/report.html


Please provide the entire setup in clear, sequential steps with explanations for each part.