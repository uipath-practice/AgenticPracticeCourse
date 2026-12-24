# You did it!

!!! tip "Congratulations!"

    You've built a complete agentic invoice-matching process from scratch.

---

## What you built

Everything works as planned! The process is now complete. It retrieves invoice PDFs, extracts and validates data using IXP, routes exceptions to human review, sends rejection emails, and stores approved records for payment processing. All orchestrated by Maestro.

Using UiPath Platform services has never been so easy!

Summary:

| Component | Role |
|-----------|------|
| **Robot** | Retrieves an invoice PDF from the Storage Bucket |
| **AI Agent** | Extracts data with IXP, looks up the Purchase Order, and runs 2-way matching |
| **Human task** | Presents the mismatch summary in Action Center for review |
| **API connectors** | Sends the rejection email and stores approved records in Data Fabric |

This is a production-pattern process. The same design (Robot → Agent → Human → API) applies to a wide range of real-world document processing scenarios.

---

## Next steps

### 1. Deploy and run your process from Maestro dashboard

Your process is now complete. Deploy it to your "**Personal Workspace**" and run it like any other UiPath process. It triggers robotic and agentic jobs automatically, in the right sequence, involving humans only when needed.

!!! info "Publish or deploy?"
    Publishing uploads your solution to a feed as a versioned package. Deploying rolls that package out to a folder with everything it needs, so that you can run it. **Deploy** does both in one go.

1. Open your solution in **Studio Web** and click **Deploy**. It's the default action of this button; its drop-down menu also lets you publish without deploying.
2. Keep **Create a new deployment**, set **Pack to** to **Personal**, and click **Deploy**.

    ![Deploy settings for the 2-Way Matching Solution](you-did-it.images/deployment-start-W.png){ .screenshot width="900" }

3. Wait until all steps are green, then click **Go to folder** to see your deployed solution.

    ![Deployment successful screen with the Go to folder button](you-did-it.images/deployment-complete-W.png){ .screenshot width="900" }

4. Trigger a run from **Orchestrator** or **Maestro**.
5. Watch the execution trace end-to-end from the **Maestro** dashboard:

![Maestro instance management view showing a BPMN process map and two running process instances](you-did-it.images/maestro-instance-management.png){ .screenshot width="900" }

### 2. Explore Maestro analytics

After a few runs, head over to **Maestro** to explore execution details for each transaction. Here is how the analytics view looks:

- Transaction-level execution details
- End-to-end process flow visualization
- Exception and escalation rates


![Maestro monitoring view with heatmap overlay showing execution counts across the invoice-matching workflow](you-did-it.images/maestro-monitoring-heatmap.png){ .screenshot width="900" }

---

## Keep iterating

**Improve the agent prompt**

- The current prompt misses some edge cases, for example similar-but-not-identical line item descriptions.
- Modify the system prompt and re-test with the same invoices.
- Measure how the matching decision changes.

**Test the boundaries**

- Set `in_FailureProbability` to different values and run multiple times.
- Deliberately submit an invoice with a missing PO ID and observe the human review path.

**Expand the process**

- Add a second document type (e.g. credit notes).
- Introduce a new escalation path for high-value mismatches.
- Connect the approval path to an additional downstream system.

The skills you practiced here (prompt engineering, agentic orchestration, human-in-the-loop design, API integration) are the building blocks of modern enterprise automation. Keep experimenting. Change the prompts. Break things. Fix them. That's how it sticks.

---

## Learn more

| Resource | Description |
|----------|-------------|
| [UiPath Academy](https://academy.uipath.com/) | Official learning paths for Agent Builder and Maestro |
| [UiPath Documentation](https://docs.uipath.com/) | API references, platform guides, release notes |
| [UiPath Community](https://forum.uipath.com/) | Forum for questions, shared automations, and tips |
