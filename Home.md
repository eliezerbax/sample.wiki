import { Injectable } from '@angular/core'; 
import { HttpClient } from '@angular/common/http'; 
import { of, Observable } from 'rxjs'; 
import { Selo } from './models/selo';
import { SeloResponse } from './models/response';

@Injectable({ providedIn: 'root' })
export class SelosService {
  private apiUrl = 'https://localhost:7169/api/selo';

  private mockSelos: Selo[] = [
    { id: 1, nome: 'Bronze', descricao: 'Descrição do Selo Bronze', pontuacaoInicial: 10, pontuacaoFinal: 100 },
    { id: 2, nome: 'Prata', descricao: 'Descrição do Selo Prata', pontuacaoInicial: 302, pontuacaoFinal: 405 },
    { id: 3, nome: 'Ouro', descricao: 'Descrição do Selo Ouro', pontuacaoInicial: 800, pontuacaoFinal: 900 },
  ];

  constructor(private http: HttpClient) { }

  getSelos(): Observable<Selo[]> {
    return of(this.mockSelos);
  }

  getSeloById(id: number): Observable<Selo | null> {
    const selo = this.mockSelos.find(s => s.id == id) || null;
    return of(selo);
  }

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
  

  createOrUpdateSelo(selo: Selo): Observable<Selo> {
    const existingSelo = this.mockSelos.find(s => s.nome.toLowerCase() ==  selo.nome.toLowerCase());
    if (existingSelo) {
      return this.updateSeloMock({ ...existingSelo, ...selo });
    } else {
      return this.createSelo(selo);
    }
  }

  createSelo(selo: Selo): Observable<Selo> {
    const newId = this.mockSelos.reduce((acc, cur) => Math.max(acc, cur.id), 0) + 1;
    const newSelo: Selo = { ...selo, id: newId };
    this.mockSelos.push(newSelo);
    return of(newSelo);
  }

  createSeloApi(selo: Selo): Observable<Selo> {
    return this.http.post<Selo>(`${this.apiUrl}`, selo);
  }

  updateSelo(selo: Selo): Observable<Selo> {
    return this.http.put<Selo>(`${this.apiUrl}/${selo.id}`, selo);
  }

  deleteSelo(id: number): Observable<any> {
    return this.http.delete(`${this.apiUrl}/${id}`);
  }
}