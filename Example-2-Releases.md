```c#
using Hqub.MusicBrainz.API;
using Hqub.MusicBrainz.API.Entities;
using System;
using System.Linq;
using System.Threading.Tasks;

public class Example2
{
    public static async Task Run()
    {
        try
        {
            await Search(Quote("Massive Attack"), "Mezzanine");
        }
        catch (Exception e)
        {
            Console.WriteLine(e.Message);
        }
    }

    public static async Task Search(string band, string album)
    {
        // Search for an artist by name.
        var artists = await Artist.SearchAsync(band);

        var artist = artists.Items.First();

        // Build an advanced query to search for the release.
        var query = new QueryParameters<Release>()
        {
            { "arid", artist.Id },
            { "release", album },
            { "type", "album" },
            { "status", "official" }
        };

        // Search for an release by title.
        var releases = await Release.SearchAsync(query);

        Console.WriteLine("Total matches for '{0}': {1}", album, releases.Count);

        // Get the oldest release (remember to sort out items with no date set).
        var release = releases.Items.Where(r => r.Date != null).OrderBy(r => r.Date).First();

        // Get detailed information of the release, including recordings and release-group.
        release = await Release.GetAsync(release.Id, "recordings", "release-groups");

        Console.WriteLine();
        Console.WriteLine("Details for {0} - {1} ({2})", artist.Name, release.Title, release.Date.Substring(0, 4));
        Console.WriteLine();

        // Get the oldest medium associated with the release.
        var medium = release.Media.First();

        foreach (var track in medium.Tracks)
        {
            // The song length.
            var length = TimeSpan.FromMilliseconds((int)track.Length);

            Console.WriteLine("{0,3}  {1}  ({2:m\\:ss})", track.Number, track.Recording.Title, length);
        }
            
        await GetLyrics(medium.Tracks.First());
    }

    static async Task GetLyrics(Track track)
    {
        // Get detailed information of the recording, including related work.
        var recording = await Recording.GetAsync(track.Recording.Id, "work-rels");

        if (recording.Relations.Count == 0)
        {
            return;
        }

        // Expect only a single work related to recording.
        var work = recording.Relations.Single().Work;

        // Get detailed information of the work, including related urls.
        work = await Work.GetAsync(work.Id, "url-rels");

        // Check if there are lyrcis available for the album.
        var lyrics = work.Relations.Where(r => r.Type == "lyrics");

        if (lyrics.Count() > 0)
        {
            Console.WriteLine();
            Console.WriteLine("You can find lyrics for track #{0} '{1}' at", track.Position, recording.Title);
            Console.WriteLine();
            Console.WriteLine("     {0}", lyrics.First().Url.Resource);
            Console.WriteLine();
        }
    }

    static string Quote(string name)
    {
        return "\"" + name + "\"";
    }
}
```