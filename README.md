# EDSP Access Workspace - preview

Public **preview build** of the EDSP (DX Enterprise Service Management) portal: a workflow tool
for system access requests and approvals, with an access profile for each employee. Published so
the demo can be opened from a link with nothing running.

**Open it:** https://abdullahelsadek21-luxsh.github.io/edsp-portal-preview/

- **Illustrative data only.** The organisation, systems, sites, people and requests are all made up.
- **No backend.** The portal's own code runs in the browser against an in-browser database;
  nothing is sent anywhere, and this browser is the only storage. Use "Reset demo" to start again.
- **Sign-in is a demo picker.** Choose a person; there is no password.
- Approvals use the portal's electronic signature: type the demo person's name to sign.

The pilot flow for System Access:

| Raised by | Steps |
|---|---|
| Senior user (Sasha Patel) | Line manager approval → QA / RP approval → Infrastructure review → DB team grants access |
| Manager (Morgan Reid) | QA / RP approval → Infrastructure review → DB team grants access |

Things to try:

1. Sign in as **Morgan Reid** (manager) and approve Sasha's request for Chloe Evans, then switch to
   **Quinn Harper** (QA), **Ian Brooks** (Infrastructure) and **Dana Cole** (DB team) in turn.
2. As Morgan, open **Employees → Ravi Nair** and use **Change** or **Remove** on a module. A
   manager's request skips the manager step and goes straight to QA.
3. As **Alex Admin** (super admin), look at **Admin → Request types** to see how a flow is built,
   **Admin → Departments** for the department list, and **Systems → QMS** for a module that offers
   only some access levels.

The source is kept privately and is not published here.
