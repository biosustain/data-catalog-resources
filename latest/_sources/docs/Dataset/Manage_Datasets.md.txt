# Manage Datasets

Managing Datasets in Data Catalog is similar to managing Projects: you can **edit** details of metadata or **archive** datasets when they are no longer needed. The steps are almost the same, but here we focus more on the dataset aspect.

➤ *Follow the steps below based on the action you want to perform.*


## Step 1: Locate your Dataset
Use the search bar in the ***top navigation*** to find your dataset.


## Step 2: Choose an Action
On the Dataset home page, click on the Metadata tab, where you will find two action buttons:

* Click **`Edit metadata`**, located ***on the top*** of the metadata section, to update dataset details 

    **or**

* Click **`Archive`**, always located on the ***top-right corner*** of the page, to archive the dataset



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
    <source src="../../_static/images/manage-dataset.mp4" type="video/mp4">
  </video>
  <p><em>Manage Datasets</em></p>
</div>
```
----------------------------

<br/>



 
```{note} 

→ Archived datasets remain visible under the **Archived** section on the Dataset List page. You can open and view them, but they cannot be edited unless you first click the **`Restore`** button on the dataset home page.

→ They also appear under the **Datasets** tab on the project home page it is linked to. This is indicated by this <img src="../../_static/images/archived_icon.png" alt="open_icon" style="height:1.2em; vertical-align:text-bottom;"> icon displayed next to the dataset name. If you hover over the icon, a note appears explaining that the dataset is archived.<br/>

→ If you unlink the archived dataset from the project, it will only appear on the Dataset List page.

```


---------------------

(manage-dataset-user-permissions)=
## Manage Dataset User Permissions

Managing dataset user permissions works similarly to managing project user permissions, but with additional options specific to files and pipelines. You can add users and assign permissions through the **Permissions** tab on the dataset home page.

### How the Permissions Tab Works
The tab displays a table view with:

* **User column:** Lists all users who have access to the dataset
* **Permissions columns:** Show the available permissions:
    * **Read:** Allows the user to view the dataset’s metadata, associated projects, and lineage (view‑only).
    * **Edit Permissions:** Allows managing user access and permissions for the dataset
    * **Edit Metadata:** Allows editing dataset details
    * **Link To:** Allows the current dataset to be linked to as the destination (**descendant**) in the dataset lineage (see {ref}`dataset-lineage`) 
    * **Archive:** Allows archiving the dataset
    * **List Files:** Allows viewing all files in the dataset
    * **Edit Files:** Allows uploading or deleting files in the dataset
    * **Download Files:** Allows downloading files
* **Actions column:** Includes:
    * **Add policy:** Saves changes when adding a new user
    * **Remove policy:** Revokes a user's access to the dataset

### Adding or Removing Users

* To **add a new user**, click **`Add user policy`**, enter their details (first name and last name), select the permissions you want to grant, and click the <img src="../../_static/images/save_icon.png" alt="open_icon" style="height:1.2em; vertical-align:text-bottom;"> icon to save your user policy.

* To **remove a user policy**, click the <img src="../../_static/images/delete.png" alt="open_icon" style="height:1.2em; vertical-align:text-bottom;"> icon in the action column.

```{note}
A user is notified by email when they are added to a dataset.
```

```{tip}
After the initial save, you can grant or remove additional permissions for a user, by selecting or deselecting the options available. Changes apply immediately.

```

<br/>

-------------------------------

<br/>

```{raw} html
<div style="text-align: center;">
  <iframe 
    width="93%" 
    height="500" 
    src="https://youtube.com/embed/7iP34_Lguts"
    title="Dataset Permissions"
    frameborder="0" 
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
    allowfullscreen>
  </iframe>
  <p><em>Dataset Permissions</em></p>
</div>
```
----------------------------

<br/>

(request-dataset-permissions)=
### Requesting Permissions

Requesting dataset permissions works the same way as requesting project permissions (see {ref}`request-permissions`). If you don't have access to a dataset, or you need
more permissions on it, you can ask for them in Data Catalog.

> For **restricted** datasets, you can only send a request if you are already on the dataset's permission list. If you are not, you won't see the dataset in Data
Catalog, so **contact the dataset owner directly**.

1. Open the dataset and click the **Permissions** tab
2. Click **`Request permissions`**
3. Select the permissions you need (permissions you already have are greyed out)
4. Optionally add a note explaining why you need them
5. Click **`Send request`**

Your request appears under **My requests** on the same tab, where you can follow its status (pending, approved or rejected) and read the reviewer's note.

```{note}
Users who manage the dataset's permissions are not notified by email yet, so it helps to let them know you have sent a request.
```

```{raw} html
  <div id="carouselDR" style="text-align:center; max-width:700px; margin:20px auto;">
    <a id="carouselDR-link" href="../../_static/images/request-permission-dataset-1.png" target="_blank">
      <img id="carouselDR-img" src="../../_static/images/request-permission-dataset-1.png" style="width:100%; border-radius:6px; border:1px solid #ddd; cursor:zoom-in;">
    </a>
    <p id="carouselDR-caption" style="color:#555; font-size:0.9em; margin-top:8px;">Steps 1–2: Permissions tab and Request permissions</p>
    <div style="margin-top:10px;">
      <button onclick="moveSlideDR(-1)" style="margin-right:10px; cursor:pointer;">&lt;</button>
      <span id="carouselDR-counter" style="font-size:0.9em; color:#555;">1 / 3</span>
      <button onclick="moveSlideDR(1)" style="margin-left:10px; cursor:pointer;">&gt;</button>
    </div>
  </div>

  <script>
    const slidesDR = [
      { src: "../../_static/images/request-permission-dataset-1.png", caption: "Steps 1–2: Permissions tab and Request permissions" },
      { src: "../../_static/images/request-permission-dataset-2.png", caption: "Steps 3–5: Choose permissions and Send request" },
      { src: "../../_static/images/request-permission-dataset-3.png", caption: "Follow your request under My requests" },
    ];
    let currentDR = 0;
    function moveSlideDR(dir) {
      currentDR = (currentDR + dir + slidesDR.length) % slidesDR.length;
      document.getElementById('carouselDR-img').src = slidesDR[currentDR].src;
      document.getElementById('carouselDR-link').href = slidesDR[currentDR].src;
      document.getElementById('carouselDR-caption').textContent = slidesDR[currentDR].caption;
      document.getElementById('carouselDR-counter').textContent = (currentDR + 1) + ' / ' + slidesDR.length;
    }
  </script>
  ```

### Reviewing requests

If you have the **Edit Permissions** permission, new requests appear under **Pending requests** on the **Permissions** tab, and a number on the tab shows how many are
waiting.

* Click **`Approve`** to grant all the requested permissions, or **`Reject`** to decline. You can add an optional note for the requester.
* A request is approved or rejected as a whole. To grant only some of the permissions, reject it and give them yourself in the permissions table.
-------------------------------

## API Availability

The actions described above can also be performed programmatically. For more details, see the following endpoints in the API Reference:

* [**/datasets**](https://datacatalog.bright.dtu.dk/api/docs#/datasets)
* [**/policies/datasets**](https://datacatalog.bright.dtu.dk/api/docs#/policies)
