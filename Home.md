{
  "inSuccess": true,
  "message": "Registros encontrados com sucesso.",
  "data": {
    "id": 1,
    "descricao": "oi",
    "nome": "oito",
    "pontuacaoInicial": 8,
    "pontuacaoFinal": 88
  },
  "code": 200
}

getSelos(): Observable<Selo[]> {       
    return this.http.get<SeloResponse>(`${this.apiUrl}/Listar`).pipe(
      map((response: SeloResponse) => response.data)
    );
  }

getSeloById(id: number): Observable<Selo | null> {
    var selo = this.http.get<SeloResponse>(`${this.apiUrl}/Listar`).pipe(
      map((response: SeloResponse) => response.data)
    ); 
   return of(selo);
  }


import { Selo } from "./selo";

export interface SeloResponse{
    inSuccess: boolean;
    message: string;
    nome:string;    
    data: Selo[];
    code: number;
}

export interface Selo {
    id: number;
    nome: string;    
    descricao?: string; 
    pontuacaoInicial: number;
    pontuacaoFinal: number;
  }
  