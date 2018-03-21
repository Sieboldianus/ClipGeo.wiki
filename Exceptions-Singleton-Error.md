In case of a singleton-error when loading data,

* either Update [DotNet Framework](https://www.microsoft.com/net/download/dotnet-framework-runtime) to newer version
* or go to folder *&#92;01_ClipGeo&#92;* and unzip `ExtractForSingletonError_DOTNET40SQL.7z`
    * this will overwrite `System.Data.SQLite.DLL` with an version that is compatible with older versions of DotNetFramework
    
    ![IR](images/exception_singleton.gif)  