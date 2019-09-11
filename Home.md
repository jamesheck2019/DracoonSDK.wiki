Welcome to the DracoonSDK wiki!

`Download`
[https://github.com/jamesheck2019/DracoonSDK/releases](https://github.com/jamesheck2019/DracoonSDK/releases)<br>

[![NuGet version (BlackBeltCoder.Silk)](https://img.shields.io/nuget/v/DeQmaTech.DracoonSDK.svg?style=plastic)](https://www.nuget.org/packages/DeQmaTech.DracoonSDK/)

# List of functions:
* GetParents
* TestServerConnection
* TestTokenValidation
* LoggedIn
* CreateOAuthClient
* GetOAuthClient
* Search
* SearchRoom
* FilterByExtensions
* FilterByClassifications
* FilterBySize
* SearchByPath
* UserInfo
* AcceptEULA
* RevokeToken
* GetFileDownloadUrl
* FileMetadata
* FolderMetadata
* RoomMetadata
* GetRoomID
* GetFilesDownloadUrlAsZip
* CreateNewFolder
* ListRooms
* ListRoot
* DeleteFile
* DeleteFolder
* DeleteRoom
* DeleteFileFolder
* DeleteMultipleFiles
* DeleteMultipleFolders
* DeleteMultipleFilesFolders
* DeleteMultipleRooms
* RenameFolder
* RenameFile
* ChangeFileClassification
* ChangeFolderClassification
* CreateRoom
* EditRoomNameOrQuota
* AddUserToRoom
* DeleteUserFromRoom
* DeleteMultipleUsersFromRoom
* DownloadFile
* DownloadFileAsStream
* DownloadMultipleFilesAsZip
* GetUploadLink
* UploadLocalFile
* GetHomeRoomSettings
* SetHomeRoomSettings
* CopyFile
* CopyAndRenameFile
* CopyMultipleFiles
* CopyFolder
* CopyAndRenameFolder
* CopyMultipleFolders
* CopyFileFolder
* CopyAndRenameFileFolder
* CopyMultipleFilesFolders
* MoveFile
* MoveAndRenameFile
* MoveMultipleFiles
* MoveFolder
* MoveAndRenameFolder
* MoveMultipleFolders
* MoveFileFolder
* MoveAndRenameFileFolder
* MoveMultipleFilesFolders
* ListTrashedFilesFolders
* EmptyRecycleBin
* Bookmark
* UnBookmark
* ListBookmarks
* ListShares
* ShareFileFolder
* UnShareFileFolder
* ShareInfo


# Code simple:
**get 10 min token (auto renewed at the end of the time)**
```vb
Dim tkn = Await MediafireSDK.GetToken.Get10MinToken("user", "pass")
```
**set client**
```vb
Dim Clnt As MediafireSDK.IClient = New MediafireSDK.MClient("token", "user", "pass")
```
**list rooms**
```vb.net
Dim RSLT = Await CLNT.ListRooms(20, 0, SortEnum.size, OrderEnum.asc)
For Each onz In RSLT.RoomsList
    DataGridView1.Rows.Add(onz.name, onz.id)
Next
```
**list root files/folders**
```vb
Dim RSLT = Await Clnt.ListRoot(fileOrFolder, Nothing, FoldersFilterEnum.public, Nothing, FoldersOrderByEnum.name, SortEnum.asc, 500, 1)
For Each onz In RSLT.response.folder_content.FoldersList
   DataGridView1.Rows.Add(onz.name, onz.FolderID, onz.total_files, onz.total_folders, onz.total_size, onz.folder_count, onz.file_count)
Next
For Each onz In RSLT.response.folder_content.FilesList
   DataGridView1.Rows.Add(onz.name, onz.FileID, ISisFunctions.Bytes_To_KbMbGb.SetBytes(onz.size), onz.filetype, onz.mimetype, onz.ImgUrl, onz.links.normal_download)
Next
```
**upload local file (without progress tracking)**
```vb.net
Dim UploadCancellationToken As New Threading.CancellationTokenSource()
Dim RSLT = Await CLNT.UploadLocalFile("C:\ureWiz.png", 7992368, ClassificationEnum.Public, UploadTypes.FilePath, "ureWiz.png", nothing, UploadCancellationToken.Token)
```
**upload local file with progress tracking**
```vb.net
Dim UploadCancellationToken As New Threading.CancellationTokenSource()
Dim prog_ReportCls As New Progress(Of MediafireSDK.ReportStatus)(Sub(ReportClass As MediafireSDK.ReportStatus)
                   Label1.Text = String.Format("{0}/{1}", (ReportClass.BytesTransferred), (ReportClass.TotalBytes))
                   ProgressBar1.Value = CInt(ReportClass.ProgressPercentage)
                   Label2.Text = CStr(ReportClass.TextStatus)
                   End Sub)
Dim RSLT = Clnt.UploadLocalFile("C:\ureWiz.png", UploadTypes.FilePath, "DestinationFolderID", "ureWiz.png", IfAlreadyExist.keep, prog_ReportCls , UploadCancellationToken.Token)
```