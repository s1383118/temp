# SmartMove HK — Presentation Script (Slides 1–12)

**Estimated duration: ~15 minutes**

---

## Slide 1 — Title Slide *(~1 min)*

Good morning / afternoon, everyone. Thank you for being here today.

My name is [Speaker Name], and together with my team members — Yiu Ho Chun, Chan Wai Hing, Lam Kai Yeung, and Li Ka Ming — we are ALIN Group 2.

Today, we are going to show you our Final Year Project: **SmartMove HK — an AI-Powered Mobility Platform**.

This project is about building a smart phone app that helps people in Hong Kong travel better, faster, and with less stress. Over the next fifteen minutes, we will walk you through the problem we found, the way we built our answer to that problem, and how our system works from the inside.

Let us begin.

---

## Slide 2 — Background: HK Transport Landscape *(~1.5 min)*

To understand why we built SmartMove HK, we first need to look at how big Hong Kong's transport system really is.

Every single day, Hong Kong sees **11.7 million trips**. That is a very large number — it means that almost everyone in the city is on the move, many of them more than once a day.

What is more, **over 90 per cent** of all trips that use a motor are made on public transport. This tells us that people in Hong Kong depend on buses, trains, ferries, and minibuses very much.

However, here is the problem for the people who ride these services: **the transport app world is highly broken up**. There is one app for the MTR, another app for the bus, yet another for the minibus, and so on. No single app brings them all together. This means that a person who takes a bus and then a train must open two or three different apps just to plan one trip.

This fact is the starting point of our whole project.

---

## Slide 3 — Hong Kong Commuting Pain Points *(~2 min)*

Now let us look more closely at what makes daily travel hard for people in Hong Kong. We found **four main pain points**.

**First**, there is a **lack of correct real-time data**. Many apps show you when the next bus or train should come, but the times are often wrong. People end up waiting much longer than the app told them they would.

**Second**, there is a **lack of tools that can tell the future about crowd levels**. Right now, you only find out a train is too full when you are already standing on the platform. No app can warn you before you leave home.

**Third**, **red minibuses have no real-time location data at all**. Red minibuses are a very common way to travel in Hong Kong, yet there is no way to know where they are or when they will come.

**Fourth**, the **user experience is poor**. Many of the apps that do exist are full of ads that pop up and cover your screen. The layouts are not easy to use. Some are slow to open. All of this makes people feel upset when they just want a simple answer to a simple question: "How do I get there?"

As you can see on the slide, the apps people must choose from — such as Google Maps, MTR Mobile, the KMB 1933 app, and the ferry app — each cover only a part of the picture, and each has its own set of problems.

---

## Slide 4 — Project Aim & Objectives *(~1.5 min)*

So, given all these problems, what did we set out to do?

Our aim is clear. We want to **build one single smart mobility platform for all of Hong Kong**.

Let me walk you through our five main goals.

**One** — bring every transport mode into one place. Whether it is the MTR, a bus, a minibus, or a ferry, the user should not need to leave our app.

**Two** — make travel faster and the whole experience better. We want people to spend less time waiting and more time getting where they need to go.

**Three** — use AI to help people make smart choices. The app should not just show data; it should think and give good advice.

**Four** — give a smooth and easy-to-reach transport answer. The app should feel natural, and every person should be able to use it without training.

**Five** — support a modern interface that works in both **English and Chinese**. Hong Kong is a city with two main languages, and our app must serve both.

---

## Slide 5 — Solution Overview *(~2 min)*

Now let me give you a top-level view of what SmartMove HK actually does.

**First**, we **bring together all transport modes into one platform**. This includes the MTR, buses, green minibuses, ferries, and — this is important — even **red minibuses**, which are usually left out by other apps. We include them with schedule data so that at least some help is there for riders.

**Second**, we provide **real-time and predictive travel data**. The app does not just tell you what is happening now; it also tries to tell you what will happen soon.

**Third**, we use **AI-based crowd prediction with an LSTM model**. LSTM stands for Long Short-Term Memory — it is a type of machine learning model that is very good at learning from patterns over time. We use it to guess how crowded a train or station will be at a given hour. On top of that, our system gives **smart route suggestions** that take crowd levels into account.

**Fourth**, the app sends **timely alerts** when there is a traffic problem or a weather warning. If a typhoon is coming or a road is closed, our users will know right away.

**Fifth**, we offer a **personal and smart travel helper** — an AI chatbot that users can talk to in plain language. They can ask things like "What is the fastest way from Tsim Sha Tsui to Disneyland?" and get a useful answer.

---

## Slide 6 — Technology Stack Summary *(~1.5 min)*

Let me now show you the tools and systems we used to build all of this. We split our technology into four groups.

**Frontend and UI** — this is what the user sees and touches. We used **React Native** with **React Native Maps** and **Expo**. React Native lets us write one set of code and run it on both iPhone and Android. Expo makes it faster to test and build the app.

**Backend and Cloud** — this is the engine behind the scenes. We used **Node.js** and **Express** to handle all the requests from the phone. For the cloud, we used **Azure Timer Triggers** and **Azure Functions**, which let us run tasks on a set time and save money by only using power when needed.

**Routing and Geo** — this is how we plan routes and work with maps. We used **OpenTripPlanner version 2.5**, which is a free, open-source route planner. It runs inside a **Docker** container. We feed it with **GTFS feeds** — that is the standard data format for public transport schedules — and map data from **OpenStreetMap**.

**Artificial Intelligence** — this is the brain of our app. We used the **Hugging Face Inference API** for natural language tasks like the chatbot. We used **Ollama** for running language models locally. And we built an **LSTM** model to predict crowd levels over time.

---

## Slide 7 — System Architecture Overview *(~2 min)*

Now, let us look at how all these parts fit together. This slide shows our full system design.

At the top left, you can see our **Route Planning Engine**. This is the OpenTripPlanner container. It takes in map data from an OSM Data Volume and gives back route answers.

At the top right is our **Mobile App**. It has UI Screens, a Service API Layer that talks to the backend, AsyncStorage for saving data on the phone, and Device Location so the app knows where the user is.

In the middle is the **Backend Layer**. This is the heart of the system. It runs on Express or Azure HTTP Triggers. Inside, it has **Route Controllers** — six of them — for Transport, Traffic, Weather, Alerts, Location, and the Chatbot. Each controller handles one area of work.

Below the backend is the **AI RAG Layer**. RAG stands for Retrieval-Augmented Generation. This part uses HuggingFace or Ollama to answer user questions. It has a RAG Retriever that looks up facts from **Vector Stores** — we have indexes for attractions, restaurants, and hiking trails. The facts come from local JSON, CSV, and vector files. The Chatbot Controller sends these grounded answers back to the mobile app through a streaming chat link.

At the bottom, you can see the **Third-Party Services** we connect to: the MTR API, the KMB API, the MiniBus data, OSM Geocoding, OSRM Routing, and Weather and Alerts APIs. These are the outside data sources that keep our app up to date.

On the right side, we show two **Runtime Modes**: the app can run locally with Express, or in the cloud with Azure Functions. There is also a **Data** box for User Session Storage.

All parts talk to each other using HTTPS and REST calls. This keeps things safe and standard.

---

## Slide 8 — Architecture Detail 1: Frontend & Client Services *(~1 min)*

Let us zoom in on the front end — the part the user holds in their hand.

Our mobile app is built with **React Native and Expo**, which gives us one code base for both iOS and Android.

Inside the app, we have **UI Screens** that the user sees, and behind them is a central **Service API Layer**. This layer is like a post office inside the phone — it takes every request and sends it to the right place on the backend.

We use **AsyncStorage** to keep data on the phone even when there is no internet. This is how we store things like the user's favourite routes and language choice.

The app also uses the phone's own **Device Location** feature to know where the user is right now.

Every single call from the phone to our server goes through **HTTPS/REST**. This means all data is sent in a safe, locked way.

---

## Slide 9 — Architecture Detail 2: Backend & Caching Logic *(~1.5 min)*

Now let us look at the backend — the server side.

The API entry point can be either **Express.js** for local testing or **Azure Functions** when we run in the cloud.

We have **six route controllers**, and each one handles a different job: Transport, Weather, Traffic, Alerts, Location, and Chatbot. This keeps the code clean and easy to manage.

One very important part of our backend is the **multi-layer cache**. We store data at three levels: **static files** for data that does not change often, **NodeCache** for fast in-memory look-ups, and a **route cache file** for saving route answers that can be used again.

We also have **optional user session storage** for keeping track of what a logged-in user is doing.

A key number to remember: our **transport cache refreshes every 60 seconds**. This means the app is never more than one minute behind what is really happening on the MTR or bus network. This balance between speed and freshness is very important — calling the outside APIs too often would slow things down, but waiting too long would give old data.

---

## Slide 10 — Architecture Detail 3: Multimodal Routing Engine *(~1.5 min)*

This slide shows how we plan routes across many types of transport.

The **Transport Controller** is the one in charge. It brings together data from two kinds of sources.

On the **owned** side, we run **OpenTripPlanner inside a Docker container**. OTP reads an **OSM Data Volume** — that is the map of Hong Kong's streets and paths — together with public transport schedules. From these, it can build routes that mix walking, buses, trains, and ferries.

On the **external** side, we connect to the **real-time Hong Kong transport APIs** — the MTR API, the KMB API, and the MiniBus data. We also use **OSM-based routing and geocoding** through OSRM and ORS. Geocoding is what turns a place name like "Mong Kok" into a set of map numbers so the computer knows where it is.

A very important design choice we made is **fallback**. If our own OTP engine cannot find a good route, we fall back to the outside APIs. And if an outside API is down, we fall back to what we have stored. This way, the user always gets some answer, even when one part of the system is not working.

All outside calls use **REST over HTTPS**, keeping every piece of data safe on the way.

---

## Slide 11 — Architecture Detail 4: Intelligent AI Services *(~1.5 min)*

Now let me talk about the smart part of our system — the AI layer.

We built our own **RAG layer**, which stands for Retrieval-Augmented Generation. The idea is simple but strong: before the AI answers a question, it first **looks up real facts** from our data. This way, the answer is grounded in truth, not just made up by the model.

For the language model itself, we use an **LLM abstraction** — that means we can switch between **HuggingFace** and **Ollama** without changing the rest of the code. This gives us the freedom to pick the best model for each task.

Our facts live in **Vector Stores**. We have three indexes: one for **attractions**, one for **restaurants**, and one for **hiking trails**. These are filled from a **knowledge base** of local JSON, CSV, and vector files that we put together from public data about Hong Kong.

When a user asks the chatbot a question, here is what happens: the Chatbot Controller sends the question to the RAG Retriever. The retriever finds the most useful facts from the vector stores. The language model then writes a reply that uses those facts. Finally, the answer is **streamed** back to the mobile app, so the user sees words appear bit by bit — just like a real chat.

This whole design makes sure our chatbot gives answers that are both helpful and based on real Hong Kong data.

---

## Slide 12 — Conclusion & Strategic Impact *(~1 min)*

Let me now wrap up what SmartMove HK means for Hong Kong.

**First**, we **improve mobility inclusion** by bringing in transport modes that other apps leave out — especially red minibuses.

**Second**, we **cut down on travel doubt** by giving people real-time and predictive data, so they know what to expect before they step out the door.

**Third**, we **use AI to help with crowd management**. By telling people which trains and stations are likely to be full, we help spread passengers more evenly across the network.

**Fourth**, we **make travel more trustworthy** through timely alerts and updates about delays, road work, and bad weather.

**Fifth**, we **make the experience better** with a personal touch and a design that works in both English and Chinese — no ads, no clutter.

**Sixth**, and perhaps most important for the long run, SmartMove HK is built to be **scalable**. It can grow as Hong Kong grows, and it supports the city's future as a **smart city**.

Thank you. We will now move to the demo, and after that, we welcome your questions.

---

*End of script — Slides 1 to 12*
