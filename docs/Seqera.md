(Seqera Workspace)=
# Seqera (WIP)

```{note}
We are still improving how Data Catalog works with Seqera. If something doesn't work as expected, please let us know (see {ref}`contact`).
```

Seqera ([Seqera Platform Cloud](https://docs.seqera.io/platform-cloud/)) is a website where you can launch Nextflow pipelines and follow their progress. Seqera itself
  does not run the pipelines. Instead, Data Catalog orchestrates setup for Seqera to run its workloads in our Azure subscription.
  
  With Data Catalog, you can also make your datasets available in Seqera, so you can use them as input for these pipelines, and copy the results back afterwards. It is set up
  in two parts:

* Each **project** has one Seqera **workspace** for each user who sets it up
* Each **dataset** you want to analyze gets its own **data registry** inside the workspace

```{tip}
  → **Seqera workspace**: your project's space in Seqera, where you choose and run pipelines. The pipelines run on Azure (Microsoft's cloud). [Learn more](https://docs.seqera.io/platform-cloud/orgs-and-teams/workspace-management)

  → **Data registry**: a copy of a dataset's files inside the workspace, so your pipeline can read them. When your pipeline finishes, you'll find the results here too.
  Copying them back to Data Catalog does not remove them from the data registry.
  In Seqera, a data registry is called a **data repository**.

  → **Nextflow**: a computational workflow orchestrator and a language to build the workflows (pipelines). It makes sure an analysis runs the same way every time. [Learn more](https://docs.seqera.io/nextflow/).
```

## Quick Overview: Data Catalog to Seqera and Back

The image below gives an overview of the whole flow and the permissions you need for each step. The sections that follow explain each step in detail.

```{figure} ../_static/images/seqera-flow-overview.png
:alt: Overview of the Seqera Flow
:width: 100%
:align: center

*Overview of the Seqera Flow*
```

## Part 1: Set Up the Project's Seqera Workspace

You only need to do this once per project. If you already have a workspace for a project, skip to Part 2.

```{important}
If this is your first time using Seqera with Data Catalog, create a Seqera account with your **@dtu.dk** email at [cloud.seqera.io](https://cloud.seqera.io), and then contact us (see {ref}`contact`) so we can add you to our Seqera organization.
```

1. Open the project you want to set up the Seqera workspace for

2. Click the **`Seqera`** tab on the project home page

3. Click **`Set up Seqera workspace`**. A progress bar will appear while the workspace is being set up.

When the workspace is ready, you will see its name and the estimated cost of computation per hour. The data registries you create in Part 2 will also be listed here.

```{note}
You must have the **Setup Workspaces** permission on the project to set up a workspace.
```

 <br/>

  ```{raw} html
  <div id="carousel3" style="text-align:center; max-width:700px; margin:20px auto;">
  <a id="carousel3-link" href="../_static/images/workspace2,3.png" target="_blank">
  <img id="carousel3-img" src="../_static/images/workspace2,3.png" style="width:100%; border-radius:6px; border:1px solid #ddd; cursor:zoom-in;">
  </a>
    <p id="carousel3-caption" style="color:#555; font-size:0.9em; margin-top:8px;">Steps: 2-3</p>
    <div style="margin-top:10px;">
      <button onclick="moveSlide3(-1)" style="margin-right:10px; cursor:pointer;"><</button>
      <span id="carousel3-counter" style="font-size:0.9em; color:#555;">1 / 3</span>
      <button onclick="moveSlide3(1)" style="margin-left:10px; cursor:pointer;">></button>
    </div>
  </div>

  <script>
    const slides3 = [
      { src: "../_static/images/workspace2,3.png", caption: "Steps: 2-3" },
      { src: "../_static/images/seqera_workspace_open.png", caption: "Seqera workspace in Data Catalog"},
      { src: "../_static/images/workspace_seqera.png", caption: "Seqera workspace in Seqera"},
    ];
      let current3 = 0;
   function moveSlide3(dir) {
      current3 = (current3 + dir + slides3.length) % slides3.length;
      document.getElementById('carousel3-img').src = slides3[current3].src;
      document.getElementById('carousel3-link').href = slides3[current3].src;
      document.getElementById('carousel3-caption').textContent = slides3[current3].caption;
      document.getElementById('carousel3-counter').textContent = (current3 + 1) + ' / ' + slides3.length;
    }
  </script>
  ```
(Seqera Workspace part2)=
## Part 2: Create a Data Registry for a Dataset

1. Open the dataset with the files you want to use as input for running Nextflow pipelines

2. Click the **`Seqera`** tab on the dataset home page

3. From the dropdown list, select the project under which you want the result dataset to be created and to which the pipeline costs will be billed.

   > Only projects where you have the **Setup Workspaces** permission will appear in the list. The dataset's primary project is selected by default and shown first.

4. Click **`Create`** 

   > You must have the **Download Files** permission on the dataset to create a data registry, as this copies its files into the Seqera workspace.

   > If the **`Create`** button is disabled, the project has no Seqera workspace yet (see Part 1).

5. After the data registry is created, click the <img src="../_static/images/info.png" alt="info_icon" style="height:1.2em; vertical-align:text-bottom;"> icon next to
  its name to see its details, and then click the **`View in Seqera Workspace`** button to open it in Seqera.

   > You can also open it in Seqera directly by clicking the <img src="../_static/images/open-seqera.png" alt="open_icon" style="height:1.2em;vertical-align:text-bottom;"> icon on the right side of the data registry.

6. In Seqera, select the pipeline you want to run and start your analysis. You can use the pipelines already in your workspace, pipelines built by the Informatics Platform, or add your own Nextflow pipeline.

```{important}
Before you launch a pipeline, change the work directory to a folder in your data registry (in Seqera it is called a **data repository**). Data Catalog sets the work directory to `az://workdirectory` by default. Changing it keeps everything for your run in one place, so the pipeline can read your input files.

Your input, work directory and output must all be in the same data registry:
   - Work directory: `az://<data registry name>/work`, for example `az://65-vasvag-85cb69/work` (temporary files, you can ignore them afterwards)
   - Input: click Browse and select the files in your data registry, for example `az://65-vasvag-85cb69/test_data.txt`
   - Output: `az://<data registry name>/results`, for example `az://65-vasvag-85cb69/results`

If you add your own pipeline, you can set the work directory when you add it. If you use a pipeline that is already in the Launchpad, change it on the launch page before you click Launch.
```

7. Once the analysis is complete, return to Data Catalog and click the **`Copy into new dataset`** button. A dialog window will appear where you can:
    * Select the **folder** you want to copy into the new dataset, or enter its path manually
    * Provide **metadata** for the new dataset. The name is pre-filled as "*data registry name* copy" and the Data type is set to **Results**, but you can change both.
    * Click **`Create dataset and copy`** to finalize the process
    * Click **`Open new dataset`** to go to the new dataset

  A new dataset containing the analysis results will be created and will be visible alongside other datasets under the **Datasets** tab on the project home page you selected in step 3. The new dataset is automatically linked to the original dataset, so you can see in its **lineage** where the results came from.

```{note}
You must have the **Add Datasets** permission on the project to use **`Copy into new dataset`**.
```

<br/>

  ```{raw} html
  <div id="carousel" style="text-align:center; max-width:700px; margin:20px auto;">
  <a id="carousel-link" href="../_static/images/data-registry2,3,4.png" target="_blank">
  <img id="carousel-img" src="../_static/images/data-registry2,3,4.png" style="width:100%; border-radius:6px; border:1px solid #ddd; cursor:zoom-in;">
  </a>
    <p id="carousel-caption" style="color:#555; font-size:0.9em; margin-top:8px;">Steps 1-4: Create a new data registry</p>
    <div style="margin-top:10px;">
      <button onclick="moveSlide(-1)" style="margin-right:10px; cursor:pointer;"><</button>
      <span id="carousel-counter" style="font-size:0.9em; color:#555;">1 / 9</span>
      <button onclick="moveSlide(1)" style="margin-left:10px; cursor:pointer;">></button>
    </div>
  </div>

  <script>
    const slides = [
      { src: "../_static/images/data-registry2,3,4.png", caption: "Steps 1-4: Create a new data registry" },
      { src: "../_static/images/step5.png", caption: "Open data registry in Seqera" },
      { src: "../_static/images/seqera-data-registry.png", caption: "Data registry in Seqera" },
      { src: "../_static/images/data-registry6.png", caption: "Select the pipeline" },
      { src: "../_static/images/change_work_directory.png", caption: "Change work directory" },
      { src: "../_static/images/seqera-inputs,outputs.png", caption: "Input/Output options and launch" },
      { src: "../_static/images/seqera-data-registry-after-run.png", caption: "Data registry after the run" },
      { src: "../_static/images/data-registry7.png", caption: "Copy results back to Data Catalog" },
      { src: "../_static/images/data-registry_copyback.png", caption: "Copy results back as a new dataset" },
    ];
    let current = 0;
    function moveSlide(dir) {
      current = (current + dir + slides.length) % slides.length;
      document.getElementById('carousel-img').src = slides[current].src;
      document.getElementById('carousel-link').href = slides[current].src;
      document.getElementById('carousel-caption').textContent = slides[current].caption;
      document.getElementById('carousel-counter').textContent = (current + 1) + ' / ' + slides.length;
    }
  </script>
  ```

------------------------------------------

<br/>

```{raw} html
<div style="text-align: center;">
  <iframe 
    width="93%" 
    height="500" 
    src="https://youtube.com/embed/qF7kn2TSi8E"
    title="Using the Seqera Tab in Data Catalog"
    frameborder="0" 
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
    allowfullscreen>
  </iframe>
  <p><em>Using the Seqera Tab in Data Catalog</em></p>
</div>
```


----------------------------------------------------------------------------------------

(Manage Seqera Workspace)=
## Viewing and Managing Seqera Workspaces and Data Registries

To view your workspace and data registries, go to:
* The **`Seqera`** tab on the **project** home page: the project's workspace and all its data registries
* The **`Seqera`** tab on the **dataset** home page: the data registries created for that dataset
* The **`Pipelines`** tab on the **navigation** bar: all Seqera workspaces in one place. For each workspace, you can see the project it belongs to, the estimated cost per hour, and its data registries

```{raw} html
<div id="carousel2" style="text-align:center; max-width:700px; margin:20px auto;">
<a id="carousel2-link" href="../_static/images/seqera_project.png" target="_blank">
<img id="carousel2-img" src="../_static/images/seqera_project.png" style="width:100%; border-radius:6px; border:1px solid #ddd; cursor:zoom-in;">
</a>
  <p id="carousel2-caption" style="color:#555; font-size:0.9em; margin-top:8px;">Seqera - Project home page</p>
  <div style="margin-top:10px;">
    <button onclick="moveSlide2(-1)" style="margin-right:10px; cursor:pointer;"><</button>
    <span id="carousel2-counter" style="font-size:0.9em; color:#555;">1 / 3</span>
    <button onclick="moveSlide2(1)" style="margin-left:10px; cursor:pointer;">></button>
  </div>
</div>

<script>
  const slides2 = [
    { src: "../_static/images/seqera_project.png", caption: "Seqera - Project home page" },
    { src: "../_static/images/seqera_dataset.png", caption: "Seqera - Dataset home page"},
    { src: "../_static/images/pipelines_tab.png", caption: "Pipelines tab"},
  ];
    let current2 = 0;
 function moveSlide2(dir) {
    current2 = (current2 + dir + slides2.length) % slides2.length;
    document.getElementById('carousel2-img').src = slides2[current2].src;
    document.getElementById('carousel2-link').href = slides2[current2].src;
    document.getElementById('carousel2-caption').textContent = slides2[current2].caption;
    document.getElementById('carousel2-counter').textContent = (current2 + 1) + ' / ' + slides2.length;
  }
</script>
```


```{note}
On the **Pipelines** page you may also see workspaces with the message ***"This workspace's details are redacted due to insufficient permissions"***. These belong to projects where you don't have the **Setup Workspaces** permission, so their details are hidden from you.
```

For the **workspace** you can:
* **`Open`** it directly in Seqera, using the **<img src="../_static/images/open-seqera.png" alt="open_icon" style="height:1.2em; vertical-align:text-bottom;">** icon.
* **`Delete`:** removes the workspace and all its data registries.

From each **data registry** you can:
* **`Open`** it directly in Seqera, using the **<img src="../_static/images/open-seqera.png" alt="open_icon" style="height:1.2em; vertical-align:text-bottom;">** icon.
* **`Overwrite`:** updates the data registry in Seqera with the latest files from the dataset. Use this if you have added or changed files in the dataset after creating the data registry. Pipeline results already in the data registry are kept. Files you deleted from the dataset are not removed from the data registry.
You must have the **Download Files** permission on the dataset to use it.
* **`Copy into new dataset`:** creates a new dataset from the Seqera data registry.
* **`Delete`:** removes the data registry and all its files in Seqera, including your pipeline results. Use **`Copy into new dataset`** first if you want to keep them.


<br/>


```{warning}
**Overwrite** and **Delete** cannot be undone. Overwrite starts as soon as you click it, without asking you to confirm.
```


-------------------------------


## API Availability

The actions described in this page can also be performed programmatically. For more details, see the following endpoints in the API Reference:

* [**/pipelines**](https://datacatalog.bright.dtu.dk/api/docs#/pipelines)