# Manage Projects

This guide shows you how to manage Data Catalog Projects to keep research data structured and accessible. After a project is created, you can either **edit** its details, **archive** it, or **manage user permissions** to control access and collaboration.


➤ *Follow the steps below based on the action you want to perform.*


## Step 1: Find the Project
Use the search bar in the ***top navigation*** to find your project. Just type the project name and, if needed, add filters to refine your search results.


## Step 2: Choose an Action
On the Project home page, click on the Metadata tab, where you will find two action buttons:

* Click **`Edit metadata`**, located ***right above*** the list of project metadata, to update project details

    **or**

* Click **`Archive`**, located on the ***top-right corner*** of the page, to archive the project



## Step 3: Confirm
➤ If you choose to **`Edit metadata`**: 

After making the necessary updates, click:
   * <span style="color:#00C48C">Save</span> to apply your changes

       **or**

   * <span style="color:#FF4D4F">Cancel</span> to discard them


➤ If you choose to **`Archive`**: 

A confirmation box will appear asking you to confirm the action. 

<br/>

-------------------------------

<br/>

```{raw} html
<div style="text-align: center;">
  <video width="93%" controls autoplay loop muted playsinline>
    <source src="../../_static/images/manage-project-3.mp4" type="video/mp4">
  </video>
  <p><em>Manage Projects</em></p>
</div>
```
----------------------------

<br/>

```{note} 
Archived projects remain visible under the **Archived** section on the Project List page. You can open and view them, but they cannot be edited unless you first click the **`Restore`** button on the Project Home page.
```

<br/>

----------------------------------
(manage-project-user-permissions)=
## Manage Projects User Permissions

As the project creator, you have full control over the project. You can add users and assign permissions through the **Permissions** tab on the project home page.


### How the permissions Tab Works
The tab displays a table view with:

* **User column:** Lists all users. Your name appears at the top, followed by any additional users you add.
* **Permissions columns:** Show the available permissions:
    * **Read:** Allows the user to view the project's metadata and associated datasets (view‑only)
    * **Edit Permissions:** Allows managing user access and permissions
    * **Edit Metadata:** Allows editing project details and the project's DMP (Data Management Plan)
    * **Add Datasets:** Allows adding datasets to the project, either by creating new or adding (and removing) existing ones (see also: {ref}`Datasets-tab`)
    * **Archive:** Allows archiving the project 
    * **Setup Workspaces:** Allows setting up and managing the project's Seqera workspace and its data registries
* **Actions column:** Includes the available actions:  
    * **Add policy:** Saves changes when adding a new user
    * **Remove policy:** Revokes a user's access



### Adding or Removing Users

* To **add a new user**, click **`Add user policy`**, enter their details (first name and last name), select the permissions you want to grant, and click the <img src="../../_static/images/save_icon.png" alt="open_icon" style="height:1.2em; vertical-align:text-bottom;"> icon to save your user policy.
* To **remove a user policy**, click the <img src="../../_static/images/delete.png" alt="open_icon" style="height:1.2em; vertical-align:text-bottom;"> icon in the action column.

```{note}
A user is notified by email when they are added to a project.
```

```{tip}
To grant or remove permissions for a user, simply click or unclick the options available. Changes apply immediately.
```


<br/>

-------------------------------

<br/>

```{raw} html
<div style="text-align: center;">
  <iframe 
      width="93%" 
      height="500" 
      src="https://youtube.com/embed/gWkbCJqNazw"
      title="Project Permissions"
      frameborder="0" 
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
      allowfullscreen>
   </iframe>
  <p><em>Project Permissions</em></p>
</div>
```

----------------------------

<br/>



(request-permissions)=
  ### Requesting Permissions

  If you don't have access to a project, or you need more permissions on it, you can ask for them in Data Catalog.

  1. Open the project and click the **Permissions** tab
  2. Click **`Request permissions`**
  3. Select the permissions you need (permissions you already have are greyed out)
  4. Optionally add a note explaining why you need them
  5. Click **`Send request`**

  Your request appears under **My requests** on the same tab, where you can follow its status (pending, approved or rejected) and read the reviewer's note.

   > For **restricted** projects, you can only send a request if you are already on the project's permission list. If you are not, you won't see the project in Data Catalog, so **contact the project owner directly**.

  ```{note}
  Users who manage the project's permissions are not notified by email yet, so it helps to let them know you have sent a request.
  ```

  

  ```{raw} html
  <div id="carouselPR" style="text-align:center; max-width:700px; margin:20px auto;">
    <a id="carouselPR-link" href="../../_static/images/permission-request-1.png" target="_blank">
      <img id="carouselPR-img" src="../../_static/images/permission-request-1.png" style="width:100%; border-radius:6px; border:1px solid #ddd; cursor:zoom-in;">
    </a>
    <p id="carouselPR-caption" style="color:#555; font-size:0.9em; margin-top:8px;">Steps 1–2: Permissions tab and Request permissions</p>
    <div style="margin-top:10px;">
      <button onclick="moveSlidePR(-1)" style="margin-right:10px; cursor:pointer;">&lt;</button>
      <span id="carouselPR-counter" style="font-size:0.9em; color:#555;">1 / 3</span>
      <button onclick="moveSlidePR(1)" style="margin-left:10px; cursor:pointer;">&gt;</button>
    </div>
  </div>

  <script>
    const slidesPR = [
      { src: "../../_static/images/permission-request-1.png", caption: "Steps 1–2: Permissions tab and Request permissions" },
      { src: "../../_static/images/permission-request-2.png", caption: "Steps 3–5: Choose permissions and Send request" },
      { src: "../../_static/images/permission-request-3.png", caption: "Follow your request under My requests" },
    ];
    let currentPR = 0;
    function moveSlidePR(dir) {
      currentPR = (currentPR + dir + slidesPR.length) % slidesPR.length;
      document.getElementById('carouselPR-img').src = slidesPR[currentPR].src;
      document.getElementById('carouselPR-link').href = slidesPR[currentPR].src;
      document.getElementById('carouselPR-caption').textContent = slidesPR[currentPR].caption;
      document.getElementById('carouselPR-counter').textContent = (currentPR + 1) + ' / ' + slidesPR.length;
    }
  </script>
  ```

  ### Reviewing requests

  If you have the **Edit Permissions** permission, new requests appear under **Pending requests** on the **Permissions** tab, and a number on the tab shows how many are waiting.

  * Click **`Approve`** to grant all the requested permissions, or **`Reject`** to decline. You can add an optional note for the requester.
  * A request is approved or rejected as a whole. To grant only some of the permissions, reject it and give them yourself in the permissions table.


----------------------------

## API Availability

The actions described above can also be performed programmatically. For more details, see the following endpoints in the API Reference:

* [**/projects**](https://datacatalog.bright.dtu.dk/api/docs#/projects)
* [**/policies/projects**](https://datacatalog.bright.dtu.dk/api/docs#/policies)


