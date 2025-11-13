/run-benchmark-sdk.sh
============================================
  Caliper Benchmark - SDK Connector
============================================

📋 Step 1: Checking Fabric Network Status...
✅ Fabric network is running

📋 Step 2: Checking Chaincode Deployment...
✅ SensorContract is deployed

📋 Step 3: Navigating to Caliper Workspace...
✅ In workspace: /home/sabbir/PROJECTS/working_with_explorer/water_sensor_ranking_in_privet_block_chain/caliper-workspace

📋 Step 4: Checking Caliper SDK Binding...
✅ SDK connector is already installed

============================================
  Starting Benchmark Execution
============================================

Configuration:
  - Benchmark Config: benchmarks/config.yaml
  - Network Config: networks/fabric-network-sdk.yaml
  - Workers: 2
  - Rounds: 2
  - Transactions per round: 100
  - Target TPS: 50

⏳ Running benchmark (this will take ~20 seconds)...

2025.11.09-22:47:18.930 info  [caliper] [cli-launch-manager]    Set workspace path: /home/sabbir/PROJECTS/working_with_explorer/water_sensor_ranking_in_privet_block_chain/caliper-workspace
2025.11.09-22:47:18.930 info  [caliper] [cli-launch-manager]    Set benchmark configuration path: /home/sabbir/PROJECTS/working_with_explorer/water_sensor_ranking_in_privet_block_chain/caliper-workspace/benchmarks/config.yaml
2025.11.09-22:47:18.931 info  [caliper] [cli-launch-manager]    Set network configuration path: /home/sabbir/PROJECTS/working_with_explorer/water_sensor_ranking_in_privet_block_chain/caliper-workspace/networks/fabric-network-sdk.yaml
2025.11.09-22:47:18.931 info  [caliper] [cli-launch-manager]    Set SUT type: fabric
2025.11.09-22:47:18.935 info  [caliper] [benchmark-validator]   No observer specified, will default to `none`
2025.11.09-22:47:18.935 info  [caliper] [caliper-engine]        Starting benchmark flow
2025.11.09-22:47:18.935 info  [caliper] [caliper-engine]        Network configuration attribute "caliper.command.start" is not present, skipping start command
2025.11.09-22:47:18.946 error [caliper] [caliper-engine]        Error while performing "test" step: Error: Network configuration version 1.0 is not supported anymore, please use version 2
    at CaliperEngine.connectorFactory [as adapterFactory] (/home/sabbir/PROJECTS/working_with_explorer/water_sensor_ranking_in_privet_block_chain/caliper-workspace/node_modules/@hyperledger/caliper-fabric/lib/FabricConnectorFactory.js:125:15)
    at CaliperEngine.run (/home/sabbir/PROJECTS/working_with_explorer/water_sensor_ranking_in_privet_block_chain/caliper-workspace/node_modules/@hyperledger/caliper-core/lib/manager/caliper-engine.js:109:64)
    at process.processTicksAndRejections (node:internal/process/task_queues:95:5)
    at async LaunchManager.handler (/home/sabbir/PROJECTS/working_with_explorer/water_sensor_ranking_in_privet_block_chain/caliper-workspace/node_modules/@hyperledger/caliper-cli/lib/launch/lib/launchManager.js:81:30)
2025.11.09-22:47:18.946 info  [caliper] [caliper-engine]        Network configuration attribute "caliper.command.end" is not present, skipping end command
2025.11.09-22:47:18.947 error [caliper] [cli-launch-manager]    Benchmark execution failed with error code: 6
Usage:
 caliper launch manager --caliper-bind-sut fabric:2.2 [other options]

Options:
  --help, -h           Show usage information  [boolean]
  --version            Show version information  [boolean]
  --caliper-bind-sut   The name and version of the platform to bind to  [string]
  --caliper-bind-cwd   The working directory for performing the SDK install  [string]
  --caliper-bind-args  Additional arguments to pass to "npm install". Use the "=" notation when setting this parameter  [string]
  --caliper-bind-file  Yaml file to override default (supported) package versions when binding an SDK  [string]

Error: Benchmark execution failed with error code: 6
    at LaunchManager.handler (/home/sabbir/PROJECTS/working_with_explorer/water_sensor_ranking_in_privet_block_chain/caliper-workspace/node_modules/@hyperledger/caliper-cli/lib/launch/lib/launchManager.js:89:23)
    at process.processTicksAndRejections (node:internal/process/task_queues:95:5)