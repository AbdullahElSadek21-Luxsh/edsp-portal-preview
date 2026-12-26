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

The line manager comes from the employee's record in the QMS list, so the person raising the request
can't choose who approves it.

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
3. As **Alex Admin** (super admin), look at **Admin → Request types** to see how a form is built,
   **Admin → Approval flows** to change a flow and check where a request will go, and
   **Systems → QMS** for a module that offers only some access levels.
4. **Delegation:** as **Morgan Reid**, open the profile menu (top right) → **My profile**, name
   **Quinn Harper** as a delegate and set today as an away day. Then sign in as Quinn: Morgan's
   line manager approvals appear in Quinn's Approvals, and the signature records "delegate for
   Morgan Reid". Sasha sees on the form and on the request that Quinn is covering. Only steps assigned to Morgan by name are delegated, never QA, IT or DB steps.
5. **Withdraw:** as **Sasha Patel**, open one of their requests that is still awaiting approval and
   select **Withdraw**, with a reason. It closes as Withdrawn; once the work step is reached it can
   no longer be withdrawn.
6. **Employees:** open someone to see their current access by system, any move or leaver flag from
   QMS, and **Export PDF** for their access statement. **Sync from QMS** loads the employee list.

The source is kept privately and is not published here.
