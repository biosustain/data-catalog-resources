# Files

**Files** are the smallest data units in the system. Each file belongs to a dataset and represents a single piece of data, such as a sequence file, image, table, or model output in a specific format.


## Standard Upload

Once your dataset has been successfully created in Data Catalog, you can start adding files or directories directly from the dataset's home page. The upload options are located on the **Files** tab.

There are two ways to upload:

* **`Drag & Drop`** files or folders from your computer directly into the upload area

* Click **`New`** button to open a menu with the following options:
    * **`Create folder`** — create a new empty folder within the current directory
    * **`Upload files`** — select individual files from your local storage
    * **`Upload folder`** — upload an entire folder (ideal for keeping related files together)
    * **`Advanced upload`** — for large data uploads (see [Advanced Upload](advanced-upload))

➤ Once uploaded, files will appear in the list with details such as **name**, and **upload date**, making it easy to keep track of their content. You can switch between **grid view** <img src="../../_static/images/grid-view.png" alt="grid-view" style="height:1.2em; vertical-align:text-bottom;"> and **list view** <img src="../../_static/images/list-view.png" alt="list-view" style="height:1.2em; vertical-align:text-bottom;"> in the top-right corner of the files section.


```{note}
If a file with the same name already exists, a **`File conflict`** dialog appears — choose **`Cancel upload`** or **`Upload as copy`** to keep both files.
```


```{tip}
Total upload time depends entirely on your network's upload speed. For large transfers (5+ GB), use a **wired connection** instead of Wi-Fi to achieve faster and more stable uploads. There is no size limit for files.
```

(advanced-upload)=
## Advanced upload
If you have a lot of large data to upload, we recommend that you use the **advanced upload** option. This creates an upload location, where you can upload your files using one of the following external tools:

* AzCopy
* Azure Storage Explorer

```{warning}
 Click **`Finalize upload`** only after your upload is complete:
  - **AzCopy:** the summary shows `Final Job Status: Completed`
  - **Azure Storage Explorer:** the **Activities** panel shows all transfers as complete

 If you click it too early, the files that are still uploading will not be added to the dataset. 
```

>You can close Data Catalog while your files upload. Come back when the upload is complete to finalize it.

Let's see how to use each tool in more details:

### AzCopy
AzCopy is a command-line utility that allows you to transfer files and directories directly to the dataset's storage location.

Before you start, make sure you have AzCopy downloaded and saved on your computer. For more detailed installation instructions, see [**here**](https://learn.microsoft.com/en-us/azure/storage/common/storage-use-azcopy-v10).

```{note}
On Windows, the commands below are for Command Prompt. If you use PowerShell, start every AzCopy command with `.\azcopy` instead of `azcopy`
  (e.g. `.\azcopy login`).
```
```{note}
  On Mac, start every AzCopy command with `./azcopy` instead of `azcopy` (e.g. `./azcopy login`), and use forward slashes `"/"` in paths (e.g.
  `"/Users/YOUR_USERNAME/"` instead of `"C:\Users\YOUR_USERNAME\"`).
  ```


1. Open Command Prompt (Windows) or Terminal (Mac)
2. Navigate to where AzCopy is saved on your computer, e.g.: 

 ```{code-block}
  cd "C:\Users\YOUR_USERNAME\Downloads\azcopy_windows_amd64_10.32.1"
  ```

Keep the quotes if the folder path contains spaces (e.g. OneDrive folders).

3. Log in to AzCopy: 

```{code-block}
azcopy login
```

A link and a code will appear. Open the link in your browser, enter the code, and sign in with your Microsoft account.

4. Request a URL from Data Catalog
5. Upload files or folder using one of the following commands:

* **Specific files from the same folder:**

```{code-block}
azcopy copy "C:\Users\YOUR_USERNAME\Documents" "UPLOAD_URL" --include-pattern "file1.csv;file2.xlsx"
```

* **Entire folder:**

```{code-block}
azcopy copy "C:\Users\YOUR_USERNAME\Documents\my-data-folder" "UPLOAD_URL" --recursive
```

6. **Wait until the upload is finished.** At the end, AzCopy shows a summary. Before you continue, check that it says:

  ```
  Final Job Status: Completed
  ```

  and that the number of completed transfers matches your files.

7. Go back to Data Catalog and click **`Finalize upload`**. This will transfer the files to the dataset and make them visible in the file list.



<br/>

```{raw} html
<div style="text-align: center;">
  <iframe 
    width="93%" 
    height="500" 
    src="https://youtube.com/embed/P3ogN7lXOK8"
    title="Advanced Upload using AzCopy"
    frameborder="0" 
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
    allowfullscreen>
  </iframe>
  <p><em>Advanced Upload Using AzCopy</em></p>
</div>
```
----------------------------

(azure-storage-explorer)=
### Azure Storage Explorer
Azure Storage Explorer is a free desktop application by Microsoft. It is an alternative to AzCopy for users who prefer not to use the command line.
For more information on how to install see [**here**](https://learn.microsoft.com/en-us/azure/storage/storage-explorer/vs-azure-tools-storage-manage-with-storage-explorer?tabs=windows).

1. Request a URL from Data Catalog
2. Open Azure Storage Explorer and log in with your Microsoft account
3. Click **`plug icon`** on the left side bar to open the Connect dialog
4. Select **`ADLS Gen2 container or directory`**
5. Select **`Sign in using OAuth`** and click **`next`**
6. Select your Azure account and click **`next`**
7. Optionally give the connection a display name and paste the upload URL provided from the  Data Catalog, then click **`next`**
8. Click **`Connect`**
9. Upload your files or folders to the upload location. **Wait until the Activities panel at the bottom shows that all transfers are complete.**
10. Go back to Data Catalog and click **`Finalize Upload`** to move the files into the dataset and make them visible in the files list.

<br/>

```{raw} html
<div style="text-align: center;">
  <iframe 
    width="93%" 
    height="500" 
    src="https://youtube.com/embed/ASXulkJTnuE"
    title="Advanced Upload using Azure Storage Explorer"
    frameborder="0" 
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
    allowfullscreen>
  </iframe>
  <p><em>Advanced Upload Using Azure Storage Explorer</em></p>
</div>
```


----------------------------------

## Manage Files

You can perform basic actions on files or directories in Data Catalog. Select one or more items to use **`Download`**, **`Move`**, or **`Delete`** from the toolbar, or click the ( **⁝** ) icon on an individual file or folder for more options:

* **`Preview` (or double-click)** — view the file without downloading it
* **`Download`**
* **`Rename`**
* **`Cut`** — select the item and choose **`Cut`**. Then open the destination folder, then right-click an empty area and select **`Paste`**
* **`Copy`** — *under development*
* **`Move`** — move a file or folder to a different destination folder. You can move individual files between folders, or move an entire folder (along with its contents) into another folder.
* **`Delete`**

**Please review files before deleting to avoid accidental data loss.*

```{note}

If you move a file into a destination that already has a file with the same name, you'll be prompted to either **`Cancel`** or **`Rename and move`**, which lets you enter a new name for the incoming file before it's moved.

```


<br/>

-------------------------------

<br/>

```{raw} html
<div style="text-align: center;">
  <iframe 
    width="93%" 
    height="500" 
    src="https://youtube.com/embed/ocZYh5tAWLw"
    title="Manage Files"
    frameborder="0" 
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
    allowfullscreen>
  </iframe>
  <p><em>Manage Files</em></p>
</div>
```
----------------------------

<br/>



```{warning}
Currently, deleting a file permanently removes it from Data Catalog. However, files can still be **restored within 30 days** of deletion through the storage account. If you need to restore a file, please contact us [here](mailto:vasvag@dtu.dk?cc=pasdom@dtu.dk&subject=Data%20Catalog%20-%20File%20Restore%20Request&body=Project%2FDataset%20name%3A%0D%0A%0D%0AFile%20name%3A%0D%0A%0D%0ADate%20deleted%3A%0D) or email **vasvag@dtu.dk** (CC **pasdom@dtu.dk**).

**Keep in mind that this behavior may change in future releases.*
```


<br/>

-------------------------------------------------------

## Advanced Download

If you have a lot of large data to download, we recommend using **Azure Storage Explorer**. You can open the dataset there with a read-only URL from Data Catalog. If you don't have Azure Storage Explorer yet, see how to install it [**here**](https://learn.microsoft.com/en-us/azure/storage/storage-explorer/vs-azure-tools-storage-manage-with-storage-explorer?tabs=windows).

```{note}
You need the **Download Files** permission on the dataset. Without it, the button is greyed out.
```

1. Open the dataset and click the **Files** tab
2. Click **`Read-only dataset URL`** and copy the URL
3. Open Azure Storage Explorer and click the **`plug icon`** on the left side bar to open the Connect dialog
4. Select **`ADLS Gen2 container or directory`**
5. Select **`Shared access signature URL (SAS)`** and click **`Next`**
6. Optionally give the connection a display name and paste the URL from Data Catalog, then click **`Next`**
7. Click **`Connect`**
8. Browse the dataset's files, select what you need and click **`Download`**

>The URL is valid for **1 hour**. After that, go back to Data Catalog and create a new one. The link is read-only, so you cannot upload, change or
delete files with it.


```{raw} html
  <div id="carouselSE" style="text-align:center; max-width:700px; margin:20px auto;">
  <a id="carouselSE-link" href="../../_static/images/storage_explorer_step1,2.png" target="_blank">
  <img id="carouselSE-img" src="../../_static/images/storage_explorer_step1,2.png" style="width:100%; border-radius:6px; border:1px solid #ddd;
  cursor:zoom-in;">
  </a>
    <p id="carouselSE-caption" style="color:#555; font-size:0.9em; margin-top:8px;">Steps 1–2: Files tab and Read-only dataset URL</p>
    <div style="margin-top:10px;">
      <button onclick="moveSlideSE(-1)" style="margin-right:10px; cursor:pointer;">&lt;</button>
      <span id="carouselSE-counter" style="font-size:0.9em; color:#555;">1 / 7</span>
      <button onclick="moveSlideSE(1)" style="margin-left:10px; cursor:pointer;">&gt;</button>
    </div>
  </div>

  <script>
    const slidesSE = [
      { src: "../../_static/images/storage_explorer_step1,2.png", caption: "Steps 1–2: Files tab and Read-only dataset URL" },
      { src: "../../_static/images/storage_explorer_copy_url.png", caption: "Step 2: Copy the URL" },
      { src: "../../_static/images/storage_explorer_step3,4.png", caption: "Steps 3–4: Connect dialog and ADLS Gen2 container or directory" },
      { src: "../../_static/images/storage_explorer_step5.png", caption: "Step 5: Shared access signature URL (SAS)" },
      { src: "../../_static/images/storage_explorer_step6.png", caption: "Step 6: Paste the URL" },
      { src: "../../_static/images/storage_explorer_step7.png", caption: "Step 7: Connect" },
      { src: "../../_static/images/storage_explorer_step8.png", caption: "Step 8: Download" },
    ];
    let currentSE = 0;
    function moveSlideSE(dir) {
      currentSE = (currentSE + dir + slidesSE.length) % slidesSE.length;
      document.getElementById('carouselSE-img').src = slidesSE[currentSE].src;
      document.getElementById('carouselSE-link').href = slidesSE[currentSE].src;
      document.getElementById('carouselSE-caption').textContent = slidesSE[currentSE].caption;
      document.getElementById('carouselSE-counter').textContent = (currentSE + 1) + ' / ' + slidesSE.length;
    }
  </script>
  ```

-------------------------------


## API Availability

Some of the actions described in this page can also be performed programmatically. For more details, see the following endpoints in the API Reference:

* [**/files**](https://datacatalog.bright.dtu.dk/api/docs#/files) 
