### Week 10
- Learnt the basics of mmW; including, theory, operation, scope, and limitations.
- Researched various approaches to apply mmW radar to the application of "people tracking"
    - Decided to use **point cloud** data that could be processed through a particle filtering algorithm in order to identify a person
    - Decided on using *Doppler* data to identify moving points in a room
- Researched various methods of performing particle filtering and settled on the *DBSCAN* algorithm

### Week 11
- Learnt how to operate the WR1843BOOST including data input/output and data model
- Connected the WR1843 to the well established Texas Instruments mmW API and ran a basic demo application to obtain ranging data in a graph
- We then used this application to change various configurations in order to achieve the best-looking output for our use case. A screenshot of this testing process can be seen below.

<p float="left">
  <img src="https://github.com/blakerowden/Poseidon-Blue/blob/main/images/testing1.png" width="400" />
  <img src="https://github.com/blakerowden/Poseidon-Blue/blob/main/images/testing2.png" width="400" /> 
</p>

- Built a simple python application that uses the configuration generated from the API to visualise the doppler point cloud for a 10mx15m area running at **30fps** with latency <0.2s. An example of this application functioning can be seen below. In the image, you can see a doppler cluster shown from a team member sitting in front of the mmW radar.
<p align="center">
  <img width="550" height="450" src="https://github.com/blakerowden/Poseidon-Blue/blob/main/images/Screenshot%20from%202022-05-20%2000-08-26.png">
</p>

- Tested the tracking and achieved high accuracy up to 8m, with 3 people.

### Week 12
### Week 13