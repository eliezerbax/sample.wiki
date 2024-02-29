updateSeloMock(selo: Selo): Observable<Selo> {
    const index = this.mockSelos.findIndex(s => s.id === selo.id);
    if (index !== -1) {
      this.mockSelos[index] = selo; 
  
      if (selo.nome === 'Bronze') {
        const prata = this.mockSelos.find(s => s.nome === 'Prata');
        if (prata) {
          prata.pontuacaoInicial = selo.pontuacaoFinal + 1;
          this.updateSeloMock(prata); 
        }
      } else if (selo.nome === 'Prata') {
        const ouro = this.mockSelos.find(s => s.nome === 'Ouro');
        if (ouro) {
          ouro.pontuacaoInicial = selo.pontuacaoFinal + 1;
          this.updateSeloMock(ouro); 
        }
      }
    }
    return of(selo);
  }


  [HttpPut]
  [ProducesResponseType(StatusCodes.Status200OK)]
  [ProducesResponseType(StatusCodes.Status400BadRequest)]
  [ProducesResponseType(StatusCodes.Status404NotFound)]
  public async Task Put([FromBody] UpdateSeloDTO selo)
  {
      try
      {
          await _seloService.UpdateSeloAsync(selo);
      }
      catch (Exception ex)
      {
          BadRequest(ex);
      }
  }

namespace SINOP.Application.Dtos.Request
{
    public class UpdateSeloDTO
    {     
        public int Id { get; set; } 
        public string Descricao { get; set; } = null!;
        public string Nome { get; set; } = null!;
        public int PontuacaoInicial { get; set; }
        public int PontuacaoFinal { get; set; }
    }
}


export interface Selo {
    id: number;
    nome: string;    
    descricao?: string; 
    pontuacaoInicial: number;
    pontuacaoFinal: number;
  }
  