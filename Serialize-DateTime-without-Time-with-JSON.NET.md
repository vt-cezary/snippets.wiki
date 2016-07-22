    public class IsoDateConverter : IsoDateTimeConverter
    {
        public IsoDateConverter()
        {
            DateTimeFormat = "yyyy-MM-dd";
        }
    }

Then put the attribute over the date property:

    [JsonConverter(typeof(IsoDateConverter))]
    public DateTime Date { get; set; }