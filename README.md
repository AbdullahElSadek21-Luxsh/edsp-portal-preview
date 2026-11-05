# EDSP Access Workspace - preview

Public **preview build** of the EDSP (DX Enterprise Service Management) portal: a workflow tool
for system access requests and approvals, with an access profile for each employee. Published so
the demo can be opened from a link with nothing running.

**Open it:** https://abdullahelsadek21-luxsh.github.io/edsp-portal-preview/

- **Illustrative data only.** The organisation, systems, sites, people and requests are all made up.
- **No backend.** The portal's own code runs in the browser against an in-browser database;
  nothing is sent anywhere, and this browser is the only storage. Use "Reset demo" to start again.
- **Sign-in is a demo picker.** Choose a person (line manager, QA, IT Infrastructure, DB team,
  HR or super admin); there is no password.
- Approvals use the portal's electronic signature: type the demo person's name to sign.

Things to try:

1. Sign in as **Morgan Reid** (line manager), open **Employees → Ravi Nair**, and use **Change**
   or **Remove** on a module. The request opens pre-filled and goes through the approval flow.
2. Use **Request access** on the same profile: modules Ravi already holds or has in progress
   are not offered, so a duplicate request cannot be raised.
3. Switch to **Quinn Harper** (QA), **Ian Brooks** (Infrastructure) and **Dana Cole** (DB team)
   in turn to approve and complete it, then check the **Access** report.

The source is kept privately and is not published here.
