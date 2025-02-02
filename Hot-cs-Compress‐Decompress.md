# Compress & Decompress strings
These Methods use [GZip](http://wikipedia.org/wiki/Gzip)Stream & [Base64](http://wikipedia.org/wiki/Base64) to Compress & Decompress string-data.
```C#
private static string Compress(string input)
{
    using (var memoryStream = new MemoryStream())
    {
        using (var gzipStream = new GZipStream(memoryStream, CompressionLevel.SmallestSize))
        using (var writer = new StreamWriter(gzipStream))
        {
            writer.Write(input);
        }
        return Convert.ToBase64String(memoryStream.ToArray());
    }
}

private static string Decompress(string input)
{
    try
    {
        using (var memoryStream = new MemoryStream(Convert.FromBase64String(input)))
        using (var gzipStream = new GZipStream(memoryStream, CompressionMode.Decompress))
        using (var reader = new StreamReader(gzipStream))
        {
            return reader.ReadToEnd();
        }
    }
    catch (Exception ex)
    {
        return input;
    }
}
```