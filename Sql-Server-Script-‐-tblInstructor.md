USE [db_a4dfbb_test]

GO

/****** Object:  Table [dbo].[tbl_instructor]    Script Date: 16/04/2024 11:21:46 p. m. ******/

SET ANSI_NULLS ON

GO

SET QUOTED_IDENTIFIER ON

GO

CREATE TABLE [dbo].[tbl_instructor](

	[id] [bigint] IDENTITY(1,1) NOT NULL,

	[nombre] [varchar](50) NOT NULL,

	[apellido] [varchar](50) NOT NULL,

PRIMARY KEY CLUSTERED 

(

	[id] ASC

)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = 

OFF) ON [PRIMARY]

) ON [PRIMARY]

GO