# 🧺 Valient Laundry — Smart Pickup &amp; Delivery Logistics System

&gt; **Course**: Information Systems Project Management &amp; DevOps (ISAPMD)  
&gt; **Project Path**: Path A — Real Client Case Study  
&gt; **Client**: Valient Laundry (Jababeka Area)  
&gt; **Team**: Group 6 (Ps, Ben, Sam)

---

## 📌 1. Project Overview &amp; Business Context

Valient Laundry is a local laundry business in the Jababeka area operating an evening courier pickup and delivery service (**16:00 – 20:00 WIB**). 

### 🚨 As-Is Pain Points
* **Manual WhatsApp Dispatch Bottleneck**: Front-desk admin manually re-types customer names, addresses, and phone numbers from individual WhatsApp chats into unorganized text lists.
* **Zigzag Driving &amp; Fuel Waste**: Couriers receive unstructured address lists, causing inefficient driving paths across Jababeka, wasted fuel, and courier fatigue.
* **Missed Express Deadlines**: Express packages carry a strict **17:00 WIB delivery deadline** (within the first hour of the shift). Unsorted text lists often mix Express and Regular orders, risking late deliveries.
* **Zero Tracking &amp; Proof**: Customers send repetitive follow-up messages asking for order status, while admins have no visibility into courier progress or drop-off proof.

### 💡 To-Be Proposed Solution
* **0% Customer Friction**: Customers continue ordering via WhatsApp without downloading apps or registering accounts.
* **Smart Admin Dispatcher**: 1-click web interface to convert incoming WhatsApp chats into digital tasks with service-type flags (*Express* vs. *Regular*).
* **Courier Express Priority Queue**: Mobile view for couriers that automatically pins **Express orders (due by 17:00 WIB)** to the top and clusters Jababeka addresses geographically.
* **Automated Status &amp; Photo Proof**: 1-tap WhatsApp deep link triggers (*Picked Up*, *In Transit*, *Delivered*) with digital photo proof upload.

---

## 🏗️ 2. System Architecture &amp; Tech Stack

```text
  [ CLIENT (0% FRICTION) ]            [ APP &amp; LOGIC LAYER ]           [ DATABASE &amp; INFRA ]
  ┌───────────────────────┐          ┌─────────────────────┐         ┌────────────────────┐
  │ WhatsApp Chat         │ ───────► │ Admin Web           │ ──────► │ Supabase           │
  │ (Customer Interface)  │          │ Dispatcher          │         │ (PostgreSQL DB)    │
  └───────────────────────┘          └──────────┬──────────┘         └─────────▲──────────┘
                                                │                              │
  ┌───────────────────────┐          ┌──────────▼──────────┐                   │
  │ Courier Mobile Queue  │ ◄─────── │ Express Priority    │ ──────────────────┘
  │ (PWA / Mobile Web)    │          │ &amp; Zone Clustering   │
  └───────────────────────┘          └──────────┬──────────┘
                                                │
                                     ┌──────────▼──────────┐
                                     │ WhatsApp Deep Links │
                                     │ (wa.me Integration) │
                                     └─────────────────────┘

```
