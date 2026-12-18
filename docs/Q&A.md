# Q&A

<details>
<summary><strong>Why should I use Data Catalog?</strong></summary>
Data Catalog gives you one place to keep your research data and everything that describes it, instead of files on a laptop and details in someone's head.

In practice it means:

* **You can find things again.** Projects and datasets are searchable by name, description, creator, and metadata — including data from colleagues you were given access to.
* **Your data has context.** A file on its own says little. A dataset in Data Catalog records what it is, how it was generated, and which instrument produced it.
* **You control who sees what.** Permissions are set per project and per dataset, so you decide what stays restricted and what is visible to BRIGHT.
* **You can trace where results came from.** Lineage links raw data to processed data to results, which is what makes an analysis reproducible later.
* **Your data is ready for analysis.** Files are stored in the Azure Data Lake, so you can run Nextflow pipelines on them through Seqera without moving anything.
</details>

<br/>

(data-lake-vs-data-catalog)=
<details>
<summary><strong>What is the difference between "Data Lake" and "Data Catalog"?</strong></summary>

**Data Lake** is an Azure solution for storing files in the cloud. **Data Catalog** is an in-house data management solution that uses its own managed instance of Data Lake.

Data Catalog does not store your files itself. It works with two storage locations:

* A **metadata database**, holding the information about your data — your projects, datasets, and files, with their descriptions, permissions, and relationships.
* The **Azure Data Lake**, a cloud storage holding the files themselves.

Each file entry in Data Catalog points to the matching file in its underlying Data Lake instance. So when you open a dataset, the metadata you see comes from the database, while the file you download comes from the Data Lake.

This is also why the Advanced upload uses AzCopy or Azure Storage Explorer: those tools write your files straight to the Data Lake, and **`Finalize upload`** tells Data Catalog to register them.
</details>

<br/>

<details>
<summary><strong>My files are already on the O drive. Why should I start using Data Catalog?</strong></summary>

The O drive keeps your files, but not the information about them. What a file contains, how it was produced and which experiment it belongs to is only known from its name, its folder, or the person who made it. When that person leaves, or after some time has passed, this information is often lost.

In Data Catalog, your files are stored together with this information (metadata). In practice it means you can:

* **Find data.** Search across all projects and datasets you have access to by name, description, creator and metadata.
* **Share data.** Add users to a project or dataset from the **Permissions** tab and choose what each of them can do (e.g., only read, download files, or edit files).
* **Trace results.** Lineage connects datasets across stages (e.g., raw → processed → results), so you can always go back to the raw data behind a result.
* **Analyze data.** Run Nextflow pipelines on your datasets through Seqera.

This way, your data can still be found and understood later, also by people who were not involved in the work.

</details>

<br/>

<details>
<summary><strong>How does Data Catalog protect my data from being lost?</strong></summary>

Data Catalog stores your metadata and your files separately and protects them in different ways (see {ref}`What is the difference between "Data Lake" and "Data Catalog"? <data-lake-vs-data-catalog>` for more on how this works):

* **Metadata** (the descriptions, permissions and relationships of your projects, datasets and files) is stored in the Data Catalog database, which is backed up daily.
* **Files** are stored in the Azure Data Lake (Region: West Europe). If a file is deleted, it can be restored within 30 days. Contact us to restore it.

At the moment, the files are stored in two regions, so there is always a second copy in another location. Losing data this way is very unlikely, but for important data that cannot be produced again (e.g., raw data), we recommend keeping your own copy as well, for example on the O drive.

To protect files from being deleted by mistake, you can remove the **Edit Files** permission from users in the dataset's **Permissions** tab (see {ref}`manage-dataset-user-permissions`). Without it, users cannot upload, move or delete files.

</details>

<br/>

<details>
<summary><strong>How does Data Catalog relate to the other platforms at BRIGHT?</strong></summary>

Each platform covers a different part of the data lifecycle:

* **Benchling** is the LIMS (Laboratory Information Management System), where experiments are designed and recorded.
* **Azure Data Lake** is the cloud storage service where research data files live.
* **Seqera** is a web app where you launch Nextflow pipelines and follow their progress. The pipelines run on Azure cloud resources (e.g. virtual machine, storage).
* **Data Catalog** is where your data is registered, described, and made findable.

You link a Benchling project when creating a project in Data Catalog, the files themselves are stored in its underlying Azure Data Lake instance, and you set up a Seqera workspace for the project and create a data registry for each dataset you want to analyze. So Data Catalog is the layer that connects these platforms, not a replacement for any of them.

</details>

<br/>

<details>
<summary><strong>Do I still need Benchling if I use Data Catalog?</strong></summary>

Yes. The two serve different purposes.

**Benchling** is your lab data and metadata management system. It has electronic lab notebook to record your experiments, protocols and results as well as other custom-made metadata standards to register your experimental entities such as samples, plasmids, microbial strains.

**Data Catalog** is usually where the "complementary" research data from experimental work is registered and described — for example, large sequencing datasets and downstream analytical data. It improves data provenance from your wet-lab work through to your dry-lab data, and makes the data findable and reusable later, also by people who were not involved in the experiment.

When you create a project in Data Catalog, you can link it to the matching Benchling project, so the experimental record and the data stay connected.

</details>

<br/>

<details>
<summary><strong>Is there a size limit for uploading files?</strong></summary>

No, there is no size limit. If you need to upload more than 5GB, we recommend using the advanced upload {ref}`advanced-upload` option instead of drag and drop. It lets you upload files with AzCopy or Azure Storage Explorer.

</details>

<br/>

<details>
<summary><strong>What pipelines can I run?</strong></summary>

Pipelines run through Seqera and must be written in **Nextflow**.

You can run:

* **Predefined pipelines** available in your **Seqera workspace** (an organizational unit that contains the resources, compute environments, and data required to run data analyses and manage your computing infrastructure)
* **Pipelines built by the Informatics Platform**
* **Your own Nextflow pipeline**, added to your workspace

If you have a pipeline or script that is not written in Nextflow, that doesn't mean you have to start over. A script can often be wrapped in a Nextflow process rather than rewritten. Get in touch with us — depending on the case, we may be able to help you move it to Nextflow so it can run in Seqera.

</details>

<br/>

<details>
<summary><strong>What does it cost to run a pipeline?</strong></summary>

Pipelines run on Azure compute, so a run has a cost. The estimated hourly cost of your workspace is shown on the project's Seqera tab and on the Pipelines page in Data Catalog.

The project you select when creating the data registry for a dataset is the one charged for the run, and it is also where the results dataset is created.

</details>

<br/>

<details>
<summary><strong>My pipeline finished — what do I do now?</strong></summary>

Results do not come back to Data Catalog automatically — you'll find them in the Seqera data registry. Copying them back to Data Catalog does not remove them from the data registry.

In Data Catalog, open the **`Seqera`** tab on the dataset home page and choose **`Copy into new dataset`**. You select the folder to copy back and fill in the metadata for the new dataset. You can also use **`Overwrite`** to replace the data registry in Seqera with the files from this dataset (this action cannot be undone).

See {ref}`Seqera Workspace` for the full steps.

</details>

<br/>

<details>
<summary><strong>Can a dataset belong to more than one project?</strong></summary>

Yes. A dataset is created under a parent project, but it can be linked/added to other projects as well.

You do this from the **Projects** tab on the dataset home page. Only projects where you have the **Add Datasets** permission will appear in the list.

This is useful when the same data is relevant to more than one project — you link/add it instead of uploading a second copy.

</details>

<br/>

<details>
<summary><strong>Can I create a project in Data Catalog before I have any data?</strong></summary>

Yes. You can create a project as soon as the work starts and fill in the metadata and the DMP, even if no data exists yet.

When data starts being produced, you create a dataset under the project and upload your files to it. Project metadata and the DMP can be updated at any time, so the project grows with your work.

</details>


