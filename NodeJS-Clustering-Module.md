# NODEJS CLUSTERING testing

used loadtest package
npx allow for use of a package without installing
n = number of request sent
c = number of concurrent request

-k for the targeted urls 

npx loadtest -n 500 -c 200 -k http://localhost:10000/api/slow

```jsx
//!devdependencies
import express from "express";
import cors from "cors";
import pg from "pg";
import cluster from "cluster";
import dotenv from "dotenv";
import os from "os";
//!ROUTES imports
import studentRoutes from "./roles/studentRoutes.js";
import assignmentRoutes from "./misc/assignments.js";
import attendanceRoutes from "./misc/attendance.js";
import gradeRoutes from "./misc/avg_grades.js";
import instructorRoutes from "./roles/instructorRoutes.js";
import userRoutes from "./roles/userRoutes.js";
import cohortRoutes from "./misc/cohort.js";
import adminRoutes from "./roles/adminRoutes.js";
import loginRoute from "./misc/loginRoute.js";
import logoutRoutes from './misc/logoutRoutes.js'

//env config pathing
dotenv.config({ path: ".env" });

const app = express();
const db = new pg.Pool({ connectionString: process.env.DATABASE_URL });

// checkto see if the curr process is the primary process or a forked one
if (cluster.isPrimary) { //if prim see total cpus aval on system 
  const totalCPUs = os.cpus().length;
  console.log(`Number of CPUs is ${totalCPUs}`);
  console.log(`Primary ${process.pid} is running`);
//loop through all CPUS and fork worker proccess === to num of cpus aval. ea cpu has a worker
  for (let i = 0; i < totalCPUs; i++) {
    cluster.fork();
  }

  cluster.on("exit", (worker) => {
    console.log(`worker ${worker.process.pid} died`);
    console.log("Let's fork another worker!");
    cluster.fork();
  });
} else {
  console.log(`Worker ${process.pid} started`);

  const logWorkerAndMemory = (req, res, next) => {
    const workerId = cluster.isWorker ? cluster.worker.id : "Master";
    const memoryUsage = process.memoryUsage().heapUsed;
    console.log(`Worker ID: ${workerId}`);
    console.log(`Memory Usage: ${memoryUsage} bytes`);
    next();
  };
  //MIDDLEWARE
  app.use(logWorkerAndMemory);
  app.use(express.json());
  app.use(cors());
  // ROUTES
  app.use("/admin", adminRoutes);
  app.use("/logout", logoutRoutes);
  app.use("/instructors", instructorRoutes);
  app.use("/students", studentRoutes);
  app.use("/users", userRoutes);
  app.use("/assignments", assignmentRoutes);
  app.use("/attendance", attendanceRoutes);
  app.use("/grades", gradeRoutes);
  app.use("/cohorts", cohortRoutes);
  app.use("/login", loginRoute);

  // ... Existing code for the clustering ...
  app.get("/status", (req, res) => {
    // Get worker id (if applicable)
    const workerId = cluster.isWorker ? cluster.worker.id : "Master";

    // Get memory usage
    const memoryUsage = process.memoryUsage();

    // Get system memory
    const totalSystemMemory = os.totalmem();
    const freeSystemMemory = os.freemem();

    // Get CPU information
    const cpus = os.cpus();

    // Respond with the gathered information
    res.status(200).json({
      workerId,
      memoryUsage,
      totalSystemMemory,
      freeSystemMemory,
      cpus,
    });
  });

  const PORT = process.env.PORT;
  //TESTING ROUTE
  app.get("/", (req, res) => {
    res.send("Hello World!");
  });
  //TESTING ROUTE
  app.get("/api/slow", function (req, res) {
    console.time("slowApi");
    const baseNumber = 7;
    let result = 0;
    for (let i = Math.pow(baseNumber, 7); i >= 0; i--) {
      result += Math.atan(i) * Math.tan(i);
    }
    console.timeEnd("slowApi");

    console.log(`Result number is ${result} - on process ${process.pid}`);
    res.send(`Result number is ${result}`);
  });

  app.listen(PORT, () => {
    console.log(`Listening on port ${PORT}`);
  });
}
 

export { app, db };
//without clustering/////////// 
// no clustering
// Target URL:          http://localhost:10000/api/slow
// Max requests:        500
// Concurrency level:   200
// Agent:               keepalive

// Completed requests:  500
// Total errors:        4
// Total time:          8.595 s
// Mean latency:        2745.2 ms
// Effective rps:       58

// Percentage of the requests served within a certain time
//   50%      2667 ms
//   90%      7127 ms
//   95%      7189 ms
//   99%      7281 ms
//  100%      7297 ms (longest request)

//with clustering///////////

// Target URL:          http://localhost:10000/api/slow
// Max requests:        500
// Concurrency level:   200
// Agent:               keepalive

// Completed requests:  500
// Total errors:        0
// Total time:          2.055 s
// Mean latency:        669.3 ms
// Effective rps:       243

// Percentage of the requests served within a certain time
//   50%      672 ms
//   90%      1211 ms
//   95%      1224 ms
//   99%      1249 ms
//  100%      1262 ms (longest request)
```